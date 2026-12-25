# ai-office

Claude Code plugin ที่ตั้งค่า AI Software House ให้โปรเจกต์ที่เปิดอยู่: agent `pm`, `architect`, `developer`, `qa-tester`, `code-reviewer`, `bug-hunter`, ไฟล์ `CLAUDE.md` (workflow ของหัวหน้า) และกระดานกลาง `docs/`

## ติดตั้ง (ครั้งเดียวต่อเครื่อง)

ในช่อง prompt ของ Claude Code (terminal):

```
/plugin install ai-office --marketplace sarawutkob11-kob/ai-office
```

ตอบ `y` เพื่อเพิ่ม marketplace แล้วเลือก scope แบบ user (Enter)

หรือจาก shell:

```
claude plugin install ai-office --marketplace sarawutkob11-kob/ai-office
```

ใน desktop app: กด + ข้างช่อง prompt → Plugins → Add marketplace ใส่ `sarawutkob11-kob/ai-office` → Add plugin

## ใช้งาน

เปิดโปรเจกต์แล้วพิมพ์

```
/ai-office:setup
```

ทำจนจบโดยไม่ถาม แล้วสรุปสิ่งที่สร้างและรายการ `TODO: ตรวจสอบ` และตั้งให้ Claude ถามก่อน `git commit` / `git push` ใน `.claude/settings.json` ของโปรเจกต์ ถ้าเจอไฟล์ลับ (เช่น `.env`) จะถามว่าต้องการห้าม Claude อ่านไหม

| คำสั่ง | ใช้เมื่อ |
|---|---|
| `/ai-office:setup` | ตั้งค่าโปรเจกต์ใหม่ |
| `/ai-office:setup ถามก่อน` | ตั้งค่าโดยเลือกเองทุกข้อ |
| `/ai-office:setup เพิ่ม debugger` | เพิ่ม agent เสริม (`debugger`, `refactorer`, `security-auditor`, `performance-engineer`, `release-engineer`, `support-engineer`, `ux-designer`) |
| `/ai-office:setup อัปเดต` | อัปเดต agent ทุกตัวและเพิ่มตัวที่ขาด ไม่ถาม สำรองก่อนแก้ (ดู [อัปเดต](#อัปเดต)) |

หลังตั้งค่า ให้เปิด session ใหม่ (agent และ `CLAUDE.md` ที่เพิ่งสร้างจะโหลดตอนเริ่ม session)

## อัปเดต

1. อัปเดต plugin จาก shell

```
claude plugin marketplace update ai-office
claude plugin update ai-office@ai-office
```

2. ปิดแล้วเปิด Claude Code ใหม่
3. ในแต่ละโปรเจกต์ที่ตั้งค่าไว้แล้ว รันคำสั่งเดียว แล้วเปิด session ใหม่อีกครั้ง

```
/ai-office:setup อัปเดต
```

ถ้า `claude plugin list` แสดงเป็น `ai-office@synced` แปลว่า plugin ซิงก์มาจากบัญชี Claude คำสั่งข้างบนใช้กับตัวนั้นไม่ได้ ให้อัปเดตจากที่ที่เพิ่ม plugin ไว้

### คำสั่ง `อัปเดต` ทำอะไร

- อัปเดต agent ทุกตัว ส่วน "AI Software House" ใน `CLAUDE.md` และ "AC ล่าสุด" ใน `spec.md` ถ้ายังไม่มี ทำจนจบโดยไม่ถาม แล้วสรุปให้
- เพิ่ม agent ที่โปรเจกต์ยังไม่มีให้ครบทุกตัว ทั้งหลักและเสริม รวมตัวที่คุณเคยลบ ยิ่ง agent เยอะยิ่งใช้ token มากขึ้นทุก session
- บรรทัดที่คุณเพิ่มเองยังอยู่ แต่ค่าที่แก้ทับบรรทัดเดิมของแม่แบบ (เช่น `model:`) จะกลับเป็นค่าแม่แบบ ข้อความเดิมดูได้ในสรุปหรือในสำเนา
- ไฟล์ชื่อซ้ำที่ไม่ใช่ของ ai-office จะไม่ถูกแตะ
- ถ้า agent หลักอยู่ที่ `~/.claude/agents/` การอัปเดตจะมีผลกับทุกโปรเจกต์ในเครื่อง โดยคง path กระดานและโฟลเดอร์ test ของ agent ชุดนั้นไว้
- ถ้ามี agent ทั้งในโปรเจกต์และที่ `~/.claude/agents/` จะอัปเดตเฉพาะชุดในโปรเจกต์
- Claude Code อาจยังขออนุญาตใช้เครื่องมือ ตามการตั้งค่าสิทธิ์ของคุณ

**สำเนาและการกู้:** ก่อนแก้ ไฟล์เดิมถูกสำรองไว้ที่ `.ai-office-backup/<วันที่-เวลา>/` ในโปรเจกต์ (git ไม่เก็บโฟลเดอร์นี้) ข้างในแยกเป็น `project/` (เทียบกับ root ของโปรเจกต์) และ `user/agents/` (คือ `~/.claude/agents/`) ถ้าต้องการย้อนกลับ ให้คัดลอกไฟล์กลับที่เดิมแล้วตัด `.bak` ออก ส่วน agent ที่เพิ่งเพิ่มให้ลบเองตามรายชื่อในสรุป

## สำหรับผู้พัฒนา

- แม่แบบอยู่ใน `templates/` แก้ที่นั่น ส่วน `commands/setup.md` มีเฉพาะขั้นตอน
- ทุกครั้งที่ปล่อยเวอร์ชันใหม่ ให้เพิ่มเลข `version` ใน `.claude-plugin/plugin.json` ไม่อย่างนั้นผู้ใช้จะไม่ได้ของใหม่
- ตรวจก่อนปล่อยด้วย `claude plugin validate .`
- เพิ่ม agent เสริมตัวใหม่ ต้องมีไฟล์ใน `templates/agents/` ที่มีข้อความ "ของ AI Software House" และมีส่วนของมันใน `templates/claude-md-extras.md` คำสั่ง `อัปเดต` จะเพิ่มให้ผู้ใช้เอง
