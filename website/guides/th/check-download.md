---
title: "ตรวจไฟล์ CommaView ที่ดาวน์โหลด"
description: "ตรวจให้แน่ใจว่าแอป CommaView ที่ดาวน์โหลดมาตรงกับที่เราเผยแพร่ทุกประการ: เทียบ checksum SHA-256 ของไฟล์กับที่แสดงบน my.commaview.com ได้ทั้งบนคอมพิวเตอร์และโทรศัพท์"
topic: account
order: 4
kind: reference
lede: "my.commaview.com แสดง checksum SHA-256 ไว้ข้างไฟล์ดาวน์โหลดทุกไฟล์: เป็นเหมือนลายนิ้วมือของไฟล์ หากไฟล์ที่คุณดาวน์โหลดมีลายนิ้วมือเดียวกัน ก็คือไฟล์ที่เราเผยแพร่ทุกประการ ไม่มีอะไรเปลี่ยนระหว่างทาง ขั้นตอนนี้ไม่บังคับ และใช้เวลาแค่นาทีเดียว"
updated: 2026-11-28
needs:
  - title: "checksum จาก my.commaview.com"
    text: "อยู่ใต้ปุ่มดาวน์โหลดบน my.commaview.com ต่อจาก **SHA-256**: ตัวอักษรและตัวเลข 64 ตัว"
  - title: "ไฟล์ที่คุณดาวน์โหลด"
    text: "ปกติอยู่ใน **ดาวน์โหลด** มีชื่อแบบ `CommaView-1.2.3.apk` (บิลด์สำหรับนักพัฒนา: `CommaView-Car-Test-…apk`)"
check: "คำสั่งแสดง **OK** (Mac, Linux) หรือ **True** (Windows) หรือ checksum ทั้งสองตรงกันทุกตัวอักษร จากนั้นติดตั้งได้เลย: [ตั้งค่า CommaView](/guides/setup)"
fixes:
  - q: "ไม่ตรงกัน"
    a: "อย่าติดตั้งไฟล์นั้น ลบทิ้ง ดาวน์โหลดใหม่จาก [my.commaview.com](https://my.commaview.com) แล้วตรวจอีกครั้ง ตรวจว่าเวอร์ชันในชื่อไฟล์ตรงกับที่แสดงบนหน้าเว็บ หากยังไม่ตรงกัน เขียนถึงเราผ่าน **Feedback** บน my.commaview.com"
  - q: "“No such file” หรือ “cannot find path”"
    a: "ไฟล์ไม่ได้อยู่ในตำแหน่งที่คำสั่งค้นหา หรือมีชื่ออื่น (ไฟล์ที่ดาวน์โหลดครั้งที่สองอาจชื่อ `CommaView-1.2.3 (1).apk`) ใช้ชื่อไฟล์ที่ถูกต้องทุกตัวอักษร หรือลากไฟล์ไปวางในหน้าต่างเทอร์มินัลเพื่อพิมพ์พาธของไฟล์"
  - q: "ต้องทำขั้นตอนนี้ไหม"
    a: "ไม่ต้อง Android ติดตั้งทับ CommaView เดิมได้เฉพาะแอปที่ลงนามด้วยคีย์ของเรา และแอปตรวจ checksum ของทุกอัปเดตที่ดาวน์โหลดเองก่อนเสนอให้ติดตั้ง การตรวจไฟล์ดาวน์โหลดแรกด้วยตัวเองมีไว้สำหรับคนที่อยากมั่นใจ"
related: [releases, setup]
---

## บน Mac

เปิด **เทอร์มินัล** (ใน แอปพลิเคชัน › ยูทิลิตี้) พิมพ์คำสั่งนี้ โดยใช้ชื่อไฟล์ของคุณและ checksum จาก my.commaview.com แล้วกดปุ่ม Return:

```sh
cd ~/Downloads
shasum -a 256 CommaView-1.2.3.apk
```

คำสั่งจะแสดง checksum และชื่อของไฟล์ ให้เทียบกับที่แสดงบน my.commaview.com หรือให้ Mac เทียบให้: ใส่ checksum จาก my.commaview.com แทน `<checksum>` แล้วคำสั่งจะแสดง `CommaView-1.2.3.apk: OK` เมื่อตรงกัน

```sh
echo "<checksum>  CommaView-1.2.3.apk" | shasum -a 256 -c
```

## บน Linux

ในเทอร์มินัล:

```sh
cd ~/Downloads
sha256sum CommaView-1.2.3.apk
```

หรือให้เทียบให้ (จะแสดง `OK`):

```sh
echo "<checksum>  CommaView-1.2.3.apk" | sha256sum -c
```

## บน Windows

เปิด **PowerShell** (ค้นหาจาก เริ่ม) จากนั้น:

```powershell
Get-FileHash "$HOME\Downloads\CommaView-1.2.3.apk"
```

checksum จะแสดงเป็นตัวพิมพ์ใหญ่: ไม่เป็นไร ตัวพิมพ์ใหญ่หรือเล็กไม่มีผล หรือให้เทียบให้ (จะแสดง `True`):

```powershell
(Get-FileHash "$HOME\Downloads\CommaView-1.2.3.apk").Hash -eq "<checksum>"
```

## บนโทรศัพท์ Android

Android ไม่มีเครื่องมือตรวจ checksum ในตัว แอปตรวจ checksum จาก Google Play (ค้นหา “hash checker” หรือ “checksum”) ทำได้: เปิดไฟล์ APK ในแอปนั้น เลือก **SHA-256** แล้ววาง checksum จาก my.commaview.com เพื่อเทียบ

บนโทรศัพท์จะข้ามขั้นตอนนี้ก็ได้: แอปตรวจทุกอัปเดตเอง และ [การเผยแพร่ CommaView ทำงานอย่างไร](/guides/releases#signed-and-matched) อธิบายวิธีลงนามรุ่นที่เผยแพร่
