# Version History — HiDock Sync Android

## v1.8 (2026-12-25)
**Requirement:** log จาก v1.7 — import 25 ไฟล์ใหม่ล้มเหลวทั้งหมด: 23 ไฟล์เป็นรูปแบบ `ogg` และ 2 ไฟล์ (`Rec31`, `Rec28`) เป็น `unknown` ผู้ใช้เลือกให้ upload เป็น `.ogg` แล้วจะลองกับ batch ตี 2 ฝั่ง PC

**สาเหตุ (จาก log):**
- ไฟล์ entry `0x0a` เป็น **Ogg Opus** (หัวไฟล์ `OggS` + `OpusHead`) ไม่ใช่ mp3
- 2 ไฟล์ `unknown` ไม่ใช่รูปแบบใหม่ แต่เป็น bug ดาวน์โหลดที่มีมาตั้งแต่ต้น: `f.size` คือขนาดเสียงล้วน แต่ข้อมูลที่เครื่องส่งมี frame header 12 bytes แทรกทุก 8,180 bytes ลูปเดิมหยุดเมื่อ bytes ดิบ >= `f.size` ถ้าตอนนั้น transfer ลงตัว 65,536 พอดี เศษท้ายไฟล์จะค้างในเครื่อง → ไฟล์นั้นขาดท้ายเงียบ ๆ และไฟล์ถัดไปได้เศษนั้นมานำหน้า (`Rec32` raw 5,963,776 = 91×65,536 → `Rec31` ขึ้นต้นด้วย frame สั้น 3,081 bytes; `Rec29` raw 12,779,520 = 195×65,536 → `Rec28` เช่นกัน) ไฟล์ยิ่งใหญ่ยิ่งโดนบ่อย

**สิ่งที่แก้:**
- `downloadFromDevice()`: เดิน frame header ระหว่างรับข้อมูลแล้วนับเฉพาะ bytes เสียง หยุดเมื่อได้เสียงครบ `f.size` และ frame สุดท้ายมาครบ — ช่วงเศษท้ายอ่านแบบมี timeout (`TAIL_IDLE_MS` 3 วินาที) กันค้าง ถ้าข้อมูลไม่ได้เป็น frame จะกลับไปนับ bytes ดิบแบบเดิม (วิธีอ่านความยาว frame เหมือน `stripHDA()` ไม่ได้แตะ offset เดิม)
- `drainStale()`: ก่อนสั่งโหลดแต่ละไฟล์ ทิ้งข้อมูลที่ค้างจากคำสั่งก่อนหน้า (เช่น กดข้ามกลางไฟล์) และ log จำนวน bytes ที่ทิ้ง
- ไฟล์ Ogg Opus upload เป็น `YYYYMMDD_HHMMSS(XXmins).ogg` (`UPLOAD_FMT`) — ไม่แปลงเสียง ส่วน mp3 เหมือนเดิม รูปแบบอื่นยังไม่ upload
- `oggOpusSeconds()`: ความยาวจริงของ Ogg Opus จาก granule position ของ page สุดท้ายลบ pre-skip (48 kHz) ใช้ตั้ง `(XXmins)` แทนการประเมินจากขนาดไฟล์
- ได้เสียงน้อยกว่า `f.size` จะไม่ upload (กันไฟล์ขาดไปจองชื่อบน OneDrive แล้วถูกมองว่า sync แล้ว)

**ทดสอบแล้ว:** จำลองเครื่องด้วย node (frame 12+8,180, transfer ละ 65,536, ข้อมูลค้างข้ามไฟล์ได้เหมือนของจริง) 5 ไฟล์ต่อเนื่อง รวมขนาดเท่า `Rec32`→`Rec31` ที่เคยพัง — ได้เสียงครบตรงทุก byte และความยาวถูก **ยังไม่ได้ทดสอบกับเครื่องจริง**

**ค้าง / ต้องตามต่อ:**
- ฝั่ง PC (`PY_PersonalPortal`) ตาม handoff §5 หาไฟล์ด้วย `*.mp3|.m4a` — ยังไม่ได้แก้ให้รับ `.ogg` รอผลลอง batch ตี 2
- ไฟล์ mp3 ที่ import ไปก่อนหน้านี้อาจขาดท้ายไม่เกิน ~1 วินาทีจาก bug เดียวกัน (ไม่ได้ตรวจย้อนหลัง)
- หน้า desktop (`PY_PersonalPortal/templates/hidock.html`) น่าจะมี bug ดาวน์โหลดเดียวกัน ยังไม่ได้ตรวจ

## v1.7 (2026-12-25)
**Requirement:** หลัง v1.6 ไฟล์ใหม่ขึ้นครบแล้ว แต่เทียบกับ HiNotes พบว่าความยาวที่แอปแสดงผิดมาก (เช่น 4.48 MB แอปแสดง ~5 นาที ของจริง 37:40)

**สาเหตุ:** ไฟล์ entry version `0x0a` บีบอัดแน่นกว่าเดิมราว 8 เท่า — วัดจาก HiNotes 9 ไฟล์ได้ ~2,077 bytes/วินาที เท่ากันทุกไฟล์ (ของเดิมบนเครื่องนี้ 16,000) แอปใช้ค่าเดียวตามรุ่นเครื่อง

**สิ่งที่แก้:**
- `BYTES_PER_SEC_BY_VER` + `bpsOf(f)`: ประเมินความยาวตามรหัส version ของไฟล์ (`0x0a` = 2077) ใช้ทั้งคอลัมน์ "~นาที", filter ความยาว และ fallback ตอนตั้งชื่อไฟล์
- `sniffAudio()`: ตรวจหัวไฟล์หลัง strip header ว่าเป็น mp3/ogg/wav/amr/m4a/aac — **ถ้าไม่ใช่ mp3 จะไม่ upload** (กันไฟล์ที่ไม่ใช่ mp3 ถูกตั้งชื่อ `.mp3` เข้า pipeline ฝั่ง PC) และ log รูปแบบ + hex หัวไฟล์ไว้ให้ตัดสินใจต่อ
- สถานะตอนจบ import บอกให้ดู Log เมื่อมีไฟล์ล้มเหลว

**ยังไม่ได้ยืนยัน:** รูปแบบเสียงจริงของไฟล์ `0x0a` — รอ log จากการลอง import 1 ไฟล์

## v1.6 (2026-12-25)
**Requirement:** รายชื่อไฟล์ยังสุดที่ 2 Dec — log จาก v1.5 บนเครื่องจริงชี้สาเหตุ

**สาเหตุจริง (จาก log):** blob ดิบมีชื่อไฟล์ `.hd` 1,346 ชื่อ ชื่อสุดท้าย `2026Dec25-171459-Rec37.hda` แต่ parse ได้ 1,314 ไฟล์ — entry ของไฟล์ตั้งแต่ 2026-12-03 ขึ้นต้นด้วยรหัส version `0x0a` (ของเดิม `0x05`) ส่วน `parseDirectory()` รับเฉพาะ `0x04`/`0x05` จึงข้าม 32 ไฟล์ใหม่ทั้งหมด (คาดว่า firmware ของ P1 Mini อัพเดตช่วงนั้น — ยังไม่ได้ยืนยัน)

**สิ่งที่แก้:**
- `parseDirectory()`: รับรหัส version ทุกค่าที่ไม่ใช่ 0 (ยังต้องตามด้วย `00 00` + nameLen 11-49 + ชื่อมี `.hd` + ขึ้นต้นเป็นวันที่) — offset ของชื่อ/ขนาดไม่ได้แตะ
- เก็บรหัสไว้ใน `f.ver` และ log จำนวนไฟล์แยกตามรหัส

**หมายเหตุ:** การอ่าน directory หลาย transfer ของ v1.4 ยังจำเป็น (blob จริง ~77 KB เกิน 65,536) แต่ไม่ใช่สาเหตุของอาการนี้

**ยังไม่ได้ยืนยัน:** ไฟล์รหัส `0x0a` อาจใช้ bitrate/รูปแบบเสียงต่างจากเดิม — ค่า "~นาที" ในตาราง (คิดจาก 12,000 bytes/วินาที) อาจคลาด และต้องลอง import 1 ไฟล์ใหม่แล้วเปิดฟังว่าเล่นได้

## v1.5 (2026-12-25)
**Requirement:** ทดสอบ v1.4 บนมือถือแล้วรายชื่อไฟล์ยังสุดที่ 2 Dec เหมือนเดิม — ต้องหาสาเหตุจริงจากเครื่อง

**สิ่งที่แก้ (build วินิจฉัย ยังไม่ได้แก้อาการ):**
- `logScanDiag()`: log ขนาดของแต่ละ transfer, hex หัว/ท้ายของ directory blob, จำนวน `.hd` ที่พบใน blob ดิบ และ bytes รอบชื่อไฟล์แรก/ท้าย — ใช้แยกว่าไฟล์หายที่ขั้นรับข้อมูล, ขั้นหา entry (signature) หรือขั้นอ่านชื่อ
- log ชื่อแรก/ท้ายตามลำดับบนเครื่อง และชื่อที่ `parseDeviceName()` อ่านวันที่ไม่ออก (เดิมทิ้งเงียบ ๆ)
- ปุ่ม `📋 Copy log` ในส่วน Log (debug)

## v1.4 (2026-12-25)
**Requirement:** เปิดแอปแล้วรายชื่อไฟล์แสดงล่าสุดถึงแค่ 2 Dec — ไฟล์ที่อัดหลังจากนั้นไม่ขึ้นเลย

**สาเหตุ:** `scanFiles()` อ่าน directory ด้วย `transferIn(65536)` ครั้งเดียว พอไฟล์บนเครื่องเยอะจน directory ยาวเกิน 65536 bytes (ราว 1,100 ไฟล์) ส่วนที่เกินถูกทิ้ง เครื่องเรียงไฟล์เก่า→ใหม่ ไฟล์ล่าสุดจึงเป็นกลุ่มที่หาย

**สิ่งที่แก้:**
- `scanFiles()` อ่านต่อเนื่องจนเครื่องเงียบ 2 วินาที (`LIST_IDLE_MS`) แล้วค่อยรวมเป็น blob เดียว — มีเพดาน 16 MB กันวนไม่จบ และแสดง KB ที่อ่านได้ระหว่างสแกน
- เพิ่ม `usbRead()` / `usbReadTimeout()`: WebUSB ยกเลิก `transferIn` ที่ค้างไม่ได้ จึงเก็บ read ที่ค้างตอนหมดเวลาไว้ใน `pendingRead` ให้คำสั่งถัดไป (scan ซ้ำ / download) ใช้ต่อ ไม่งั้น read ค้างจะกินข้อมูลก้อนแรกของไฟล์ที่โหลด — `downloadFromDevice()` เปลี่ยนมาอ่านผ่าน `usbRead()`
- เพิ่ม `deframe()`: ตัด frame header 12 bytes ออกก่อน parse เพราะ entry ที่คร่อมรอยต่อ frame จะมี header แทรกกลางชื่อไฟล์ทำให้หลุด — parse ทั้งแบบดิบและแบบตัด header แล้วใช้ผลที่ได้ไฟล์มากกว่า (offset ใน `parseDirectory()` ไม่ได้แตะ)
- กันไฟล์ซ้ำตามชื่อ + log เพิ่ม: จำนวน transfer และจำนวนไฟล์ที่ parse ได้แต่ละแบบ

**ทดสอบแล้ว:** จำลอง directory 1,800 ไฟล์ (102,912 bytes, 2 transfers) ด้วย node — ได้ครบ 1,800 ไฟล์ **ยังไม่ได้ทดสอบกับ P1 Mini จริง**

**ค้าง:** หน้า desktop (`PY_PersonalPortal/templates/hidock.html`) มี bug เดียวกัน ยังไม่ได้แก้

## v1.3 (2026-08-14)
**Requirement:** เพิ่ม filter ตามความยาวไฟล์ (0-1 / 1-5 / 5-60 นาที) + filter ประเภท record (Normal / Whisper) + ปุ่ม Select New ที่เลือกเฉพาะไฟล์ยังไม่เคย sync ตาม filter ปัจจุบัน

**สิ่งที่แก้:**
- `parseDeviceName()` ระบุ `type: normal/whisper` จาก suffix ชื่อไฟล์บนเครื่อง: `-RecNN` = normal (เช่น `2026Aug14-184910-Rec11`), `-WipNN` = whisper (เช่น `2026Aug13-190718-Wip92`) — ชื่อตัวเลขล้วนที่เห็นบนเว็บ HiNotes เป็นแค่ชื่อ display ไม่ใช่ชื่อบนเครื่อง
- เพิ่ม dropdown กรองความยาว (ประเมินจากขนาดไฟล์): ทุกความยาว / 0-1 / 1-5 / 5-60 นาที — bucket 5-60 เปิดขอบบน (ไฟล์ยาวกว่า 60 นาทีอยู่ bucket นี้) กันไฟล์หลุดจากทุก filter
- เพิ่ม dropdown กรองประเภท: ทุกประเภท / Normal / Whisper + badge "W" สีม่วงหลังเวลาในตารางสำหรับไฟล์ whisper
- ปุ่ม `✓ Select New`: ล้างที่ติ๊กไว้เดิม แล้วติ๊กเฉพาะไฟล์สถานะ new (ยังไม่มีบน OneDrive) ที่ผ่านทุก filter ที่เลือกอยู่

## v1.2 (2026-07-19)
**Requirement:** ทำชื่อปุ่มให้เห็นลำดับการสแกนชัดเจนขึ้น

**สิ่งที่แก้:**
- เปลี่ยน `Scan` เป็น `1.Scan P1`
- เปลี่ยน `เช็คสถานะ OneDrive` เป็น `2.Scan OneDrive`

## v1.1 (2026-07-19)
**Requirement:** ลดช่วงเช็คสถานะ OneDrive เริ่มต้นจาก 30 วันเป็น 7 วัน และให้เลือกขยายช่วงได้เมื่อต้องการ

**สิ่งที่แก้:**
- ค่าเริ่มต้นของการเช็คสถานะและการแสดงรายการล่าสุดเป็น 7 วัน
- เพิ่มตัวเลือกช่วงเช็ค OneDrive: 7, 15, 30 หรือ 60 วันล่าสุด
- ป้าย filter รายการล่าสุดเปลี่ยนตามช่วงที่เลือก

## v1.0 (2026-07-19)
**Requirement:** POC (v0.3) ผ่านแล้ว — ต่อยอดเป็นแอปเต็ม: login OneDrive + upload อัตโนมัติ ไม่ต้องเปิดคอม

**สิ่งที่ทำ:**
- `worker/worker.js` — Cloudflare Worker (`hidock-auth`) proxy device-code flow ของ Microsoft ให้หน้าเว็บ static เรียกได้ (ติด CORS ตรง ๆ ไม่ได้) จำกัดเฉพาะ client_id ของ Microsoft Graph Command Line Tools (`14d82eec-...`, public client, ใช้ pattern เดียวกับ `outlook_sync.py` ใน PY_PersonalPortal) + จำกัด Access-Control-Allow-Origin เป็น `https://napanuwat.github.io` เท่านั้น
- Deploy แล้วที่ `https://hidock-auth.hidock-napanuwat.workers.dev` (Cloudflare account: na.productive@gmail.com, สร้าง workers.dev subdomain `hidock-napanuwat` ใหม่ครั้งแรก)
- `index.html` v1.0 — เพิ่มจาก POC:
  - Login Microsoft ผ่าน device code flow (แสดงโค้ดให้ copy → เปิด microsoft.com/link → login บัญชี personal ที่เป็นเจ้าของ OneDrive) — token เก็บใน localStorage + auto-refresh
  - เช็คสถานะไฟล์กับ OneDrive จริง (`_me/drive/root:/00 Daily Records/_P1/{date}:/children`) 30 วันล่าสุด — จุดเขียว/แดง + auto-check ไฟล์ใหม่
  - ตารางไฟล์ group ตามวัน + checkbox ทั้งวัน/ทั้งหมด + filter (30 วันล่าสุด/เฉพาะ New/ทั้งหมด)
  - Import ที่เลือก: ดาวน์โหลดจาก HiDock (โค้ดเดิมจาก POC) → strip HDA → อ่าน duration จริงจาก mp3 metadata (`<audio>` loadedmetadata, fallback เป็นสูตร bytes/16000 ถ้า decode ไม่ได้) → ตั้งชื่อ `YYYYMMDD_HHMMSS(XXmins).mp3` → สร้างโฟลเดอร์ date (ถ้ายังไม่มี) → upload แบบ chunked ผ่าน Graph upload session → เว้น 1.5 วิระหว่างไฟล์ + ปุ่มข้ามไฟล์ค้าง (ตาม UX desktop section 7)
  - Conflict behavior = `fail` ทั้งตอนสร้างโฟลเดอร์และไฟล์ (เทียบเท่า mode `skip` ของ desktop — มีอยู่แล้วไม่ทับ)

**ทางเลือกที่ตัดสินใจแล้ว (ตาม handoff §3.3):** มือถือคำนวณ duration + ตั้งชื่อ + จัด date folder เอง ฝั่ง PC (`PY_PersonalPortal` nightly) ไม่ต้องแก้อะไรเพิ่ม

**ยังไม่ทำ (ตัดไว้ตามที่ตกลง):** Inventory sync ขึ้น GitHub Gist (handoff §4) — ข้ามไว้เป็น phase ถัดไป

**ยังไม่ทดสอบ:** login flow เต็ม + upload จริงบนมือถือ (ทดสอบ Worker เองผ่าน curl แล้วว่า devicecode/CORS ทำงานถูกต้อง แต่ยังไม่ได้ลอง end-to-end จากเว็บจริงบน S23 Ultra)

## v0.3 (2026-07-19)
**Requirement:** ผู้ใช้ทดสอบแล้วยังเห็นขนาดไฟล์ผิด — ตรวจสอบพบว่า size ที่แสดง ×256 = ขนาด mp3 จริงใน `_P1` เป๊ะทุกไฟล์ ซึ่งเป็นอาการของ bug v0.1 (อ่าน size เลื่อน 1 byte) → หน้าที่เปิดอยู่เป็น cache เก่า ไม่ใช่ v0.2

**สิ่งที่แก้:**
- เพิ่ม log บรรทัดแรก "POC vX.X loaded" ให้เช็ค version ที่รันอยู่จริงได้จาก log panel เลย

## v0.2 (2026-07-19)
**Requirement:** ทดสอบบน S23 Ultra แล้ว connect + scan เจอไฟล์ + download ได้ แต่ไฟล์มาไม่เต็ม (ไฟล์ระดับชั่วโมงได้มาไม่ถึงนาที ทั้งขนาดที่แสดงและที่โหลดได้)

**สาเหตุ:** handoff §2.3 สรุปตำแหน่ง expectedBytes คลาด 1 byte — โค้ดต้นฉบับ (`PY_PersonalPortal/templates/hidock.html`) อ่าน size ที่ `offset+4+nameLen` (มี byte คั่นหลังชื่อไฟล์) ไม่ใช่ `offset+4+nameLen-1` ทำให้ size เพี้ยนและ download loop หยุดก่อนได้ข้อมูลครบ

**สิ่งที่แก้ (v0.2):**
- `parseDirectory()`: อ่าน size ที่ `i+4+nameLen` ตามต้นฉบับ
- Download command: สร้างจาก bytes ดิบของชื่อไฟล์ (`nameBytes`) แทน string ที่ trim แล้ว — เหมือนต้นฉบับ
- แก้ `Handoff_hidock_mobile.md` §2.3 ให้ถูกต้อง กันสรุปผิดซ้ำ

## v0.1 (2026-07-19)
**Requirement:** เริ่มโปรเจคจาก Handoff_hidock_mobile.md — ทำ POC ก่อน (ตาม checklist ข้อ 8) เพื่อพิสูจน์ว่า WebUSB + P1 Mini ใช้ได้จริงบน S23 Ultra ผ่าน OTG ก่อนลงแรงเขียน UI เต็ม

**สิ่งที่ทำ:**
- สร้าง `index.html` (v0.1) — หน้า POC หน้าเดียว static ล้วน:
  - Connect ผ่าน WebUSB (vendor `0x10D6` HiDock Original / `0x3887` P1 Mini)
  - claim ทุก interface, epOut = OUT ตัวแรก, epIn = IN ตัวสุดท้าย (ตาม handoff §2.2)
  - Scan files: ส่ง list command ตามรุ่น + parse directory blob (§2.3)
  - Download ต่อไฟล์ + strip HDA frame headers → เซฟ .mp3 ลง Downloads ผ่าน blob link (§2.4–2.5)
  - ปุ่ม "ข้ามไฟล์ที่ค้าง" + log panel สำหรับ debug บนมือถือ

**การตัดสินใจ (ยืนยันกับผู้ใช้แล้ว):**
- POC ก่อน → ค่อยทำ UI เต็ม + Graph API upload
- Hosting: GitHub Pages
- ข้อ 3.3: มือถือคำนวณ duration + ตั้งชื่อ + จัด date folder เอง (ฝั่ง PC ไม่ต้องแก้)
- Inventory Gist sync: ข้ามไว้เป็น phase 2
