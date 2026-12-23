# ai-office

Claude Code plugin ที่ตั้งค่า AI Software House ให้โปรเจกต์ที่เปิดอยู่: agent `pm`, `architect`, `developer`, `qa-tester`, `code-reviewer`, `bug-hunter`, ไฟล์ `CLAUDE.md` (workflow ของหัวหน้า) และกระดานกลาง `docs/`

## ติดตั้ง (ครั้งเดียวต่อเครื่อง)

repo นี้เป็น private: เครื่องที่ติดตั้งต้องมีสิทธิ์อ่าน repo และมี git credential ของ github.com อยู่แล้ว (SSH key หรือ `gh auth login` แล้ว `gh auth setup-git`)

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

ทำจนจบโดยไม่ถาม แล้วสรุปสิ่งที่สร้างและรายการ `TODO: ตรวจสอบ` ถ้าอยากเลือกเองทุกข้อ ใช้ `/ai-office:setup ถามก่อน`

หลังตั้งค่า ให้เปิด session ใหม่ (agent และ `CLAUDE.md` ที่เพิ่งสร้างจะโหลดตอนเริ่ม session)

## อัปเดต

```
/plugin marketplace update ai-office
```
