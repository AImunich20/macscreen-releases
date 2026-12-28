# MacScreen wire protocol (v1)

The Mac listens on **TCP 47800** (video, sound, control) and **UDP 47800** (discovery).
The PC always connects out, so Windows Firewall never needs an inbound rule.
All integers are little-endian. "Text" payloads are UTF-8 `key=value` lines.

## Discovery (UDP)
PC broadcasts `MSCR?1`. The Mac answers the sender with `MSCR!1\n` + text: `id` (32 hex), `name`, `port`.

## Handshake (plaintext frames: `u32 len | u8 type | payload`, len counts type + payload)
| # | dir | type | payload |
|---|-----|------|---------|
| 1 | PC→Mac | 0x01 HELLO  | `"MSCR"`, u8 version=1, pcId[16], commit[32], pcName (rest) |
| 2 | Mac→PC | 0x02 ACK    | u8 version=1, u8 flags (bit0: I know this PC), macId[16], macPub[65], macNonce[32], macName (rest) |
| 3 | PC→Mac | 0x03 REVEAL | u8 flags (bit0: use the saved key), pcPub[65], pcNonce[32] |

`commit = SHA256(pcPub || pcNonce)`, keys are ephemeral P-256 in X9.63 form.

    th   = SHA256(HELLO payload || ACK payload || REVEAL payload)
    ikm  = ECDH.x || (saved key if both flags are set, else 32 zero bytes)
    key  = HKDF-SHA256(ikm, salt=th, info, 32)   info = "mac2pc" | "pc2mac" | "pair"
    code = u32le(SHA256("MSCR-SAS" || th)[0..4]) mod 1000000, 6 digits

Without a saved key both screens show `code` and both people confirm it matches. The commitment
stops a machine in the middle from searching for a matching code. "pair" is stored as the saved key.
With a saved key, only a machine that holds it can decrypt the first record.

## Records (after the handshake)
`u32 len | AES-256-GCM ciphertext | tag[16]`, len counts ciphertext + tag. AAD is the 4 length bytes.
Nonce = 4 zero bytes + u64 counter, one counter per direction, from 0. Plaintext = `u8 type | payload`.

| type | dir | meaning |
|------|-----|---------|
| 0x10 PAIR_OK | both | "my user accepted" (sent at once when a saved key was used) |
| 0x11 CONFIG  | PC→Mac | text: `w h hz mmw mmh hidpi codecs codec quality fps audio mode pos name` |
| 0x12 KEYFRAME| PC→Mac | send a keyframe |
| 0x13 ACK     | PC→Mac | u32 frameId, sent once the frame has been presented |
| 0x14 MODE    | PC→Mac | text: `mode` = extend / main / mirror / mirrorpc, `pos` = left / right / top / bottom (either may be absent) |
| 0x15 PONG    | PC→Mac | u64 echo |
| 0x21 STATUS  | Mac→PC | text: `mode pos w h codec fps mbps latency rtt error` |
| 0x22 VIDEO   | Mac→PC | u32 frameId, u8 flags (bit0 key), u8 codec (1 H.264, 2 HEVC), u16 w, u16 h, Annex-B data |
| 0x23 AUDIO   | Mac→PC | s16le stereo 48 kHz |
| 0x25 PING    | Mac→PC | u64 |

Video is 4:2:0, 8-bit, BT.709 **full range**. Frames are never dropped after encoding: when too many
are unacknowledged the Mac skips *capture* frames, so the stream needs no periodic keyframes.
