# Open Loop Tracker: ใบเสร็จแก้วสุดท้าย — Short-Series Video AI

## วิธีใช้

ใช้ไฟล์นี้คุมคำถามค้าง, clue, payoff และสิ่งที่ห้ามเฉลยเร็ว ทุกครั้งที่เขียนหรือแก้ตอน ต้องอัปเดตตารางนี้

## Status Labels

- `open` ยังเปิดคำถามไว้
- `seeded` วาง clue แล้วแต่ยังไม่ให้ตัวละคร/คนดูเข้าใจเต็ม
- `paid-off` เฉลยหรือปิด loop แล้ว
- `blocked` รอ canon หรือการตัดสินใจจากผู้ใช้

## Open Loops

| Loop ID | Episode Opened | Question / Mystery | Audience Knows | Character Knows | Next Allowed Clue | Payoff Target | Status |
|---|---|---|---|---|---|---|---|
| OL-001 | EP001 | รอเติมจาก script | รอเติม | รอเติม | รอเติม | รอเติม | blocked |

## Clue Ledger

| Episode | Clue | Type | Who Notices | What It Suggests | Risk of Spoiler | Approved |
|---|---|---|---|---|---|---|
| EP001 | รอเติม | visual / dialogue / sound / text | รอเติม | รอเติม | รอเติม | no |

## Payoff Rules

- ห้ามปิด loop หลักในตอนเดียวกับที่เปิด เว้นแต่เป็น micro-loop สำหรับความเข้าใจฉาก
- หนึ่งตอนเผย clue สำคัญได้แค่หนึ่งอย่าง
- ถ้าคนดูเดาได้มากกว่าที่ ledger อนุญาต ให้ลด dialogue หรือ visual cue
- ถ้า AI prompt ทำให้ภาพเฉลยเกิน ให้แก้ prompt ก่อน render ใหม่

## Episode Check

ก่อนปิด script:

1. ตอนนี้เปิด loop ใหม่หรือไม่
2. ตอนนี้ปิด loop เก่าหรือไม่
3. clue ที่เพิ่มมีแค่หนึ่งอย่างหรือไม่
4. cliffhanger ชัดพอไหม
5. มีอะไรหลุด spoiler จากภาพ, subtitle, voice หรือ prompt ไหม
