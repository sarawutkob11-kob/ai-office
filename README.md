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
| `/ai-office:setup อัปเดต` | ดึงแม่แบบใหม่เข้าโปรเจกต์ที่ตั้งค่าไว้แล้ว (แสดงส่วนที่ต่างและถามก่อน) |

หลังตั้งค่า ให้เปิด session ใหม่ (agent และ `CLAUDE.md` ที่เพิ่งสร้างจะโหลดตอนเริ่ม session)

## อัปเดต

จาก shell:

```
claude plugin marketplace update ai-office
claude plugin update ai-office@ai-office
```

ปิดแล้วเปิด Claude Code ใหม่ จากนั้นรัน `/ai-office:setup อัปเดต` ในแต่ละโปรเจกต์ที่ตั้งค่าไว้แล้ว

ถ้า `claude plugin list` แสดงเป็น `ai-office@synced` แปลว่า plugin ซิงก์มาจากบัญชี Claude คำสั่งข้างบนใช้กับตัวนั้นไม่ได้ ให้อัปเดตจากที่ที่เพิ่ม plugin ไว้

## สำหรับผู้พัฒนา

- แม่แบบอยู่ใน `templates/` แก้ที่นั่น ส่วน `commands/setup.md` มีเฉพาะขั้นตอน
- ทุกครั้งที่ปล่อยเวอร์ชันใหม่ ให้เพิ่มเลข `version` ใน `.claude-plugin/plugin.json` ไม่อย่างนั้นผู้ใช้จะไม่ได้ของใหม่
- ตรวจก่อนปล่อยด้วย `claude plugin validate .`
