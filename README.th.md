![Anno for DeepSeek Harness](./assets/cover.jpg)

<p align="center">
  <a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.de.md">Deutsch</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt.md">Português</a> · <strong>ไทย</strong>
</p>

# Anno for DeepSeek Harness (เนทีฟ)

`@philmingdao/anno-dsh-native` คือการเชื่อมต่อแบบเนทีฟของ [Anno](https://github.com/philmingdao/anno) สำหรับ DeepSeek Harness ซึ่งดูแลในรีโพซิทอรีอิสระ รีโพซิทอรีหลักของ Anno รับผิดชอบ MCP ที่ใช้ร่วมกัน Skill ที่ไม่ผูกกับโฮสต์ และการแจกจ่ายสำหรับหลายเอเจนต์ ส่วนรีโพซิทอรีนี้รับผิดชอบการทำงาน ความเข้ากันได้ รุ่นเผยแพร่ และการสนับสนุนเฉพาะ DeepSeek

เซิร์ฟเวอร์ตรวจทานภายในเครื่อง เซสชันถาวร และเครื่องมือ `html_review_*` หกรายการทำงานใน process ของ Harness โดยไม่ต้องใช้ MCP bridge, process ลูก `npx` หรือเซิร์ฟเวอร์แยก

## พัฒนาด้วย DeepSeek Harness

ปลั๊กอินนี้พัฒนาและตรวจสอบด้วย DeepSeek Harness โดยตรง ใช้การประกอบ Cordis profile, tool registry, ส่วนขยาย system prompt, วงจรชีวิต fiber และ `agent.followup` ของ DSH รีโพซิทอรีมี topic [`dsh-plugin`](https://github.com/topics/dsh-plugin) เพื่อให้เครื่องมือค้นหาปลั๊กอินของ DSH พบได้

## ความสามารถหลัก

- เซิร์ฟเวอร์ตรวจทานภายในเครื่องที่ผูกกับ `127.0.0.1` เท่านั้น
- ไม่เขียนทับไฟล์ต้นฉบับ และสร้างผลลัพธ์แบบมีเวอร์ชัน
- เก็บเซสชันถาวรที่ `~/.anno/sessions` โดยค่าเริ่มต้น
- ลงทะเบียนเครื่องมือ `html_review_*` หกรายการแบบเนทีฟ
- ส่งการตรวจทานกลับสู่บทสนทนาเดิมผ่าน `agent.followup`

## ความต้องการของระบบ

- DeepSeek Harness `>=0.1.0-rc.6 <0.2.0`
- Node.js 22 ขึ้นไป

## การติดตั้ง

ก่อนเผยแพร่ scoped package บน npm ให้ติดตั้งจาก GitHub โดยตรง:

```sh
dsh plugin --profile web add github:philmingdao/anno-dsh-native
dsh web
```

ติดตั้งจากซอร์ส:

```sh
git clone https://github.com/philmingdao/anno-dsh-native.git
cd anno-dsh-native
npm test
dsh plugin --profile web add "$(pwd)"
```

## การใช้งาน

ขอให้ Harness เปิดหรือตรวจทานไฟล์ HTML ปลั๊กอินจะเปิด URL ตรวจทานภายในเครื่องและส่งผลการตรวจทานทั้งหมดกลับไปยังบทสนทนาเอเจนต์เดิม จากนั้นเอเจนต์รับ handoff และสร้าง HTML แบบ standalone ที่ผ่านการตรวจสอบแล้ว

## โปรเจกต์ที่เกี่ยวข้อง

- [Anno](https://github.com/philmingdao/anno): โปรเจกต์หลัก, MCP ที่ใช้ร่วมกัน, Skill และการเชื่อมต่อเอเจนต์อื่น
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness): runtime เนทีฟที่ใช้พัฒนาและรันปลั๊กอินนี้

## ใบอนุญาต

MIT
