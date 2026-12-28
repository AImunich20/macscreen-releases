<p align="center"><img src="docs/images/icon.png" width="112" alt="MacScreen"></p>

<h1 align="center">MacScreen</h1>

<p align="center">
  <b>เปลี่ยน PC เป็นจอของ Mac ผ่านเครือข่าย เหมือนเสียบสาย HDMI</b><br>
  Turn a Windows PC into a real macOS display, over your own network.
</p>

<p align="center">
  <a href="https://github.com/AImunich20/macscreen-releases/releases/latest/download/MacScreen-Setup.exe"><img src="https://img.shields.io/badge/Windows-MacScreen--Setup.exe-1abd99?style=for-the-badge&labelColor=0b0c0c" alt="Download for Windows"></a>
  <a href="https://github.com/AImunich20/macscreen-releases/releases/latest/download/MacScreen.dmg"><img src="https://img.shields.io/badge/macOS-MacScreen.dmg-1abd99?style=for-the-badge&labelColor=0b0c0c" alt="Download for macOS"></a>
</p>

<p align="center">
  <code>macOS 13+</code> &nbsp; <code>Windows 10 1809+</code> &nbsp; <code>HEVC / H.264</code> &nbsp; <code>AES-256-GCM</code> &nbsp; <code>signed updates</code><br>
  <a href="#ติดตั้ง">ติดตั้ง</a> · <a href="#โหมดจอ">โหมดจอ</a> · <a href="#สถาปัตยกรรม">สถาปัตยกรรม</a> · <a href="#english">English</a>
</p>

<p align="center"><img src="docs/images/home.png" width="860" alt="หน้าหลักของ MacScreen บน Windows"></p>

---

## ทำไมถึงต่างจากแอปแชร์หน้าจอ

แอปแชร์หน้าจอทั่วไปถ่ายภาพจอที่มีอยู่แล้วส่งออกไป MacScreen สร้าง **จอเสมือนในระดับ macOS** ก่อน
macOS จึงเห็น PC เป็นจอจริงอีกหนึ่งจอ และตั้งค่าได้จาก **System Settings > Displays** ตามปกติ

| | |
|---|---|
| **จัดวางได้เหมือนจอจริง** | ลากตำแหน่งจอ ตั้งจอหลัก สะท้อนจอ เลือกความละเอียดและสเกล Retina แล้ว macOS จำค่าให้แยกตาม PC แต่ละเครื่อง |
| **ลากจัดจอได้ในแอป** | หน้าตั้งค่าแบบ Ubuntu ลากจอ PC ไปซ้าย ขวา บน หรือล่างของ Mac บน Mac มีผลทันที บน PC มีผลเมื่อเชื่อมต่อ |
| **คมระดับพิกเซล** | ส่งตามความละเอียดจริงของจอ PC แบบ 1:1 สูงสุด 4K และเมื่อภาพหยุดนิ่งจะส่งซ้ำจนตัวหนังสือคมเต็มที่ |
| **หน่วงต่ำ** | เข้ารหัสและถอดรหัสด้วย GPU ไม่มีคิวสะสม ถ้าเครือข่ายช้าจะข้ามเฟรมเก่าและส่งภาพล่าสุดเสมอ |
| **เสียงมาด้วย** | เสียงของ Mac ออกที่ PC และปิดลำโพง Mac ให้ระหว่างใช้งาน |
| **เป็นส่วนตัว** | ภาพวิ่งตรงระหว่างสองเครื่อง ไม่ผ่านเซิร์ฟเวอร์ใด และเข้ารหัสทั้งหมด |

## ติดตั้ง

ต้องลงทั้งสองเครื่อง และให้อยู่ในเครือข่ายเดียวกัน

**1. บน Mac** เปิด [MacScreen.dmg](https://github.com/AImunich20/macscreen-releases/releases/latest/download/MacScreen.dmg) แล้วลากไปที่ Applications

- ถ้า macOS เตือนว่าเปิดไม่ได้: **System Settings > Privacy & Security > Open Anyway** (ทำครั้งเดียว เพราะแอปยังไม่ได้ลงทะเบียนกับ Apple)
- เปิดสิทธิ์ที่ **Privacy & Security > Screen & System Audio Recording > MacScreen** แล้วเปิดแอปใหม่

**2. บน PC** ติดตั้ง [MacScreen-Setup.exe](https://github.com/AImunich20/macscreen-releases/releases/latest/download/MacScreen-Setup.exe)

- ถ้า SmartScreen เตือน: **More info > Run anyway**

**3. เชื่อมต่อ** เลือก Mac จากรายการบน PC เทียบรหัส 6 หลักให้ตรงกันทั้งสองจอ แล้วกดยืนยัน ครั้งต่อไปไม่ต้องทำอีก

<p align="center"><img src="docs/images/pair.png" width="620" alt="จับคู่ด้วยรหัส 6 หลัก"></p>

## โหมดจอ

| โหมด | ผลลัพธ์ | เทียบกับ HDMI |
|---|---|---|
| **ขยายจอ** | PC เป็นจอเพิ่มอีกหนึ่งจอ | Extended display |
| **จอหลัก** | แถบเมนูและ Dock ย้ายมาที่ PC | Main display |
| **สะท้อนจอ** | PC แสดงภาพเดียวกับจอ Mac | Mirror |
| **สะท้อน ขนาด PC** | ทั้งสองจอเหมือนกัน โดยใช้ความละเอียดของ PC | Mirror, optimize for external |

ปุ่มลัดบน PC: `F11` เต็มจอ `Esc` ออกจากเต็มจอ `F2` แสดงสถิติ เลื่อนเมาส์เพื่อเรียกแถบเครื่องมือ

## ต่อแบบไหนเร็วที่สุด

| การเชื่อมต่อ | ความเร็วโดยประมาณ | เหมาะกับ |
|---|---|---|
| **สาย LAN ตรงหรือผ่านสวิตช์** | 1,000 Mbps ขึ้นไป นิ่งที่สุด | 4K งานที่ต้องการความลื่น |
| **Wi-Fi 5 / 6 คลื่น 5 GHz** | 300 ถึง 900 Mbps | 1080p ถึง 1440p ใช้งานทั่วไป |
| **Bluetooth** | 1 ถึง 3 Mbps | ไม่พอสำหรับภาพจอ จึงไม่ได้ใช้ |

ภาพ 1080p 60 เฟรมที่คุณภาพสูงใช้ราว 19 Mbps ส่วน 4K ใช้ราว 75 Mbps การใช้ Bluetooth ควบคู่ไม่ช่วยให้เร็วขึ้น

## สถาปัตยกรรม

```mermaid
flowchart LR
  subgraph Mac
    V[Virtual display] --> C[ScreenCaptureKit] --> E[VideoToolbox<br>HEVC / H.264]
  end
  subgraph PC
    D[Media Foundation<br>GPU decode] --> R[Direct3D 11<br>1:1 pixels]
  end
  E -- "TCP, AES-256-GCM" --> D
  R -. "acknowledge each shown frame" .-> C
```

- **ควบคุมจังหวะจากปลายทาง** PC ยืนยันทุกเฟรมหลังแสดงผลจริง Mac จึงรู้ความหน่วงจริง ปรับบิตเรต และข้ามเฟรม *ก่อน* เข้ารหัส ภาพจึงไม่แตก
- **จับคู่อย่างปลอดภัย** แลกกุญแจแบบ ECDH P-256 พร้อม commitment แล้วเทียบรหัส 6 หลัก คนดักกลางสุ่มหารหัสให้ตรงไม่ได้
- **UI เป็นเว็บ ภาพเป็น native** หน้าตั้งค่าใช้ HTML ชุดเดียวกันทั้งสองระบบ ส่วนภาพจอวาดด้วย GPU โดยตรง
- **ทนต่อความผิดพลาด** สายหลุดแล้วต่อเอง ตัวถอดรหัสค้างแล้วเริ่มใหม่เอง กุญแจหายแล้วจับคู่ใหม่ได้

รายละเอียดทุกไบต์อยู่ใน [docs/PROTOCOL.md](docs/PROTOCOL.md)

## อัปเดตอัตโนมัติ

ทั้งสองแอปอ่าน `appcast.xml` จาก Release ล่าสุด (Sparkle บน Mac และ WinSparkle บน Windows)
ไฟล์ติดตั้งทุกไฟล์เซ็นด้วย Ed25519 ไฟล์ที่ลายเซ็นไม่ตรงจะไม่ถูกติดตั้ง

## ข้อจำกัดที่ควรรู้

- ภาพถูกบีบอัด (4:2:0) ตัวหนังสือเล็กสีจัดบนพื้นสีจึงคมน้อยกว่าสาย HDMI เล็กน้อย
- วิดีโอที่มีการป้องกัน (DRM) เช่น Netflix ใน Safari จะเป็นจอดำ
- ทดสอบอัตโนมัติบน macOS 15 และ 26 รุ่น 13 และ 14 ติดตั้งได้แต่ยังไม่ได้ทดสอบ
- จอเสมือนใช้ส่วนของ macOS ที่ Apple ไม่ได้เปิดเผยเป็นทางการ macOS รุ่นใหม่อาจต้องรออัปเดตแอป

---

## English

**MacScreen** makes a Windows PC a display for your Mac. It creates a virtual monitor inside macOS, so the PC appears in
**System Settings > Displays** and can be arranged, mirrored, scaled or made the main display like a monitor on a cable.

1. **Mac:** open [MacScreen.dmg](https://github.com/AImunich20/macscreen-releases/releases/latest/download/MacScreen.dmg), drag it to Applications, and open it. If macOS blocks it, use **Privacy & Security > Open Anyway**. Allow **Screen & System Audio Recording**, then reopen the app.
2. **PC:** run [MacScreen-Setup.exe](https://github.com/AImunich20/macscreen-releases/releases/latest/download/MacScreen-Setup.exe).
3. Choose the Mac on the PC, check that both show the same 6-digit code, and confirm. You do this once.

Use a network cable for the lowest delay, or 5 GHz Wi-Fi. Bluetooth is far too slow for a screen.
Known limits: 4:2:0 compression softens small coloured text slightly, DRM video shows black, and the virtual display relies on an undocumented part of macOS. Automated tests run on macOS 15 and 26; 13 and 14 are untested.

Third-party software: [THIRD_PARTY.md](THIRD_PARTY.md)
