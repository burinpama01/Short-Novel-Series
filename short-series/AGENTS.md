# Short-Series Video AI Agent Rules

## เป้าหมาย

สร้าง workflow สำหรับดัดแปลงนิยาย `ใบเสร็จแก้วสุดท้าย` เป็น short-series video AI โดยยังรักษา canon, open loop, จังหวะเฉลย และบรรยากาศของนิยายท้ายใบเสร็จเดิม

## ขอบเขต

- โฟลเดอร์นี้ใช้สำหรับงานวิดีโอ AI เท่านั้น
- ห้ามเปลี่ยน canon หลักของนิยายจากไฟล์ต้นทางโดยตรง
- ถ้าต้องเสนอรายละเอียดใหม่ ให้เขียนเป็น `ข้อเสนอ` ไม่ใช่ `canon`
- ทุกไฟล์ต้องใช้ภาษาไทยเป็นหลัก ยกเว้นชื่อไฟล์, command, prompt token, technical term, model setting

## Source of Truth

ก่อนเขียน script, shot list, prompt หรือแก้เรื่อง ต้องเช็กตามลำดับนี้:

1. `../receipt-novel/story-bible.md`
2. `../receipt-novel/episode-ledger.md`
3. `../receipt-novel/character-bible.md`
4. `../receipt-novel/world-rules.md`
5. `../receipt-novel/menu-bible.md`
6. `../receipt-novel/forbidden-changes.md`
7. `story-bible.md`
8. `season-outline.md`
9. `character-bible.md`
10. `open-loop-tracker.md`

ถ้าไฟล์ canon หลักยังไม่มี ให้บอกผู้ใช้ก่อนว่าเอกสารใน `short-series` เป็น scaffold ไม่ใช่ canon สมบูรณ์

## Folder Map

- `00-bible/` เก็บ bible, visual bible, world lock, continuity note
- `01-scripts/` เก็บ script รายตอน
- `02-shotlists/` เก็บ shot list, scene breakdown, camera plan
- `03-prompts/` เก็บ prompt สำหรับ image/video/voice/music
- `04-assets/` เก็บภาพ, เสียง, reference, logo, menu visual
- `05-edits/` เก็บ timeline, edit notes, subtitle draft
- `06-final/` เก็บ final render และ export package
- `07-analytics/` เก็บผลโพสต์, retention note, comment insight

## File Roles

- `story-bible.md` สรุปแกนเรื่องสำหรับเวอร์ชันวิดีโอ
- `season-outline.md` วาง arc รายซีซันและรายตอน
- `character-bible.md` คุมตัวละคร, look, voice, behavior
- `open-loop-tracker.md` คุมคำถามค้าง, clue, payoff, ห้ามเฉลยเร็ว
- `ep-001-script.md` script ตอนแรกสำหรับ production

## Video Adaptation Rules

- หนึ่งตอนควรเล่าได้ภายใน 30-90 วินาที เว้นแต่ผู้ใช้กำหนดใหม่
- หนึ่งตอนเผยได้แค่หนึ่ง clue สำคัญ
- ทุกตอนต้องมี hook ใน 3 วินาทีแรก
- ทุกตอนต้องจบด้วยคำถาม ภาพค้าง หรือเสียง/ข้อความที่พาไปตอนถัดไป
- ห้ามให้ prompt สร้างภาพหรือเหตุการณ์ที่ขัดกับ canon
- ห้ามให้ AI เติมตัวละคร ฉาก พลัง หรือกฎโลกใหม่เอง
- ต้องแยก `สิ่งที่เห็นในภาพ`, `เสียงพูด`, `เสียงบรรยากาศ`, `ข้อความบนจอ`, `prompt`

## Episode Done Criteria

ก่อนถือว่าตอนหนึ่งพร้อมผลิต ต้องมี:

- script อ่านแล้วเข้าใจแม้ไม่รู้ตอนก่อนหน้า
- hook, scene, clue, emotional beat, cliffhanger
- open loop ที่เพิ่มหรือปิดแล้วถูกอัปเดตใน `open-loop-tracker.md`
- shot list แยกช็อตชัดเจน
- prompt ไม่ขัดกับ character/world/story bible
- asset list ระบุสิ่งที่ต้องสร้างหรือหา
- note สำหรับ final edit และ subtitle

## Safety

- ห้ามใส่ secret, API key, token หรือ customer private data
- ห้ามใช้ภาพ/เสียงของบุคคลจริงโดยไม่มีสิทธิ์
- ถ้าจะใช้เพลง ฟอนต์ ภาพ หรือเสียง commercial ต้องระบุ license
- ถ้าจะ publish จริง ต้องตรวจสิทธิ์ asset และ brand ก่อน
