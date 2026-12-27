<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=venom&color=0:F87171,100:FCD34D&height=200&section=header&text=Aileron%20Protocol&fontSize=64&fontAlignY=52&fontColor=FFF7ED" width="100%" alt="Aileron Protocol" />
</p>

<div align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/Language-English_🇺🇸-f4b393?style=for-the-badge&logo=translate&logoColor=black" alt="English" /></a>
  <a href="README.th.md"><img src="https://img.shields.io/badge/Language-ภาษาไทย_🇹🇭-e8c5c8?style=for-the-badge&logo=translate&logoColor=black" alt="Thai" /></a>
</div>

<br />

<div align="center">
  <a href="https://github.com/fifidayone/aileron-protocol/releases"><img src="https://img.shields.io/badge/-v4.3.7-f87171?style=for-the-badge&logo=github&logoColor=black" alt="v4.3.7" /></a>
  <img src="https://img.shields.io/badge/-Antigravity_2.0-c3b1e1?style=for-the-badge&logo=google&logoColor=black" alt="Antigravity 2.0" />
  <img src="https://img.shields.io/badge/-Gemini-fcd34d?style=for-the-badge&logo=googlegemini&logoColor=black" alt="Gemini" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/-CC_BY--NC--SA_4.0-e2c08a?style=for-the-badge&logo=creative-commons&logoColor=black" alt="CC BY-NC-SA 4.0" /></a>
</div>

<br />

[`Aileron/GEMINI.md`](Aileron/GEMINI.md) คือชุดกฎสำหรับวางใช้งานบน Antigravity 2.0 และ **Gemini** (Neon, Carbon, Helium, Hydrogen) โดยปรับจูนให้เข้ากับ **Gemini Neon** เป็นพิเศษ ออกแบบให้ทำงานร่วมกับ harness ของระบบโดยไม่เขียนกฎซ้ำซ้อน รองรับครบทั้งงานทั่วไป, โหมด Orchestrator (`exit_plan_mode`), งาน `/swarm` และงานแบบ unattended (`/goal`, `/automation`, `/schedule`, workflows)

<br />

| หมวด | ขอบเขตที่คุม |
| :--- | :--- |
| **Scope** | ลำดับความสำคัญของคำสั่ง, การเปิดทางให้ Orchestrator (`exit_plan_mode`) และ `/swarm`, ท้วงจุดผิดตรง ๆ ก่อนลงมือ และแยกกติกาโหมด unattended ระหว่าง `/goal` กับ `cron`/`automation`/`workflow` ชัดเจน (`NEEDS APPROVAL:` / `BLOCKED` พร้อม revert งานค้างครึ่งทางหรือที่พังโดยเก็บงานที่ผ่านแล้วไว้) |
| **Safety** | ขออนุญาตก่อนลง dependency ใหม่ แก้แบบ breaking รันคำสั่งที่ทำลายของเดิม หรือทำ external side effects (แยกขอบเขต pre-approve ชัดเจน), ปกป้อง diff เดิมของผู้ใช้ (ห้ามลบ/ทับ/stash/stage/commit โดยไม่ขอ ห้ามใช้ whole-file `git checkout`/`restore` และใน cron/automation เลี่ยงแก้ไฟล์ที่ dirty หากไม่ได้สั่งตรง), ห้าม commit/push/expose secrets และกัน prompt injection จากข้อมูลภายนอก |
| **Execution** | แยกงานอ่าน/รีวิวออกจากงานแก้ไฟล์หรือสั่งงาน (อนุญาต local non-mutating repro), ส่งต่อผ่าน `exit_plan_mode`, ใช้ native file/media tools แทน shell workarounds, ลอง direct fetch ก่อนเรียก `browser` บน static URL, แก้เรียบง่ายตรงเป้า และคุม recurring schedule/cleanup hygiene |
| **Debug & Verify** | ไล่ repro หรือ trace ให้เห็นปัญหาก่อนแก้ revert แนวทางที่แก้ไม่ผ่าน หยุดเมื่อติดลูปปิงปองหรือไม่คืบหน้า และรัน configured checks (targeted tests, project/package typecheck, check-only lint/format บนไฟล์ที่แก้ หรือ scoped pre-commit โดยไม่แก้ diff อื่น) |
| **Communication** | ทำตาม strict format (`code-only`, `diff-only`, JSON) ตรงตามสั่ง ไม่เกริ่นนำ/ไม่ใส่ boilerplate แยกข้อเท็จจริงออกจากข้อสันนิษฐานให้ชัด ปรับความลึกและพลังให้เข้ากับโจทย์ และสรุปเฉพาะสิ่งที่แก้กับ check ที่รันจริง |

## การติดตั้ง

คัดลอก [`Aileron/GEMINI.md`](Aileron/GEMINI.md) ไปวางที่:

| ขอบเขต | ตำแหน่งไฟล์ |
| :--- | :--- |
| Global (macOS / Linux) | `~/.gemini/GEMINI.md` |
| Global (Windows) | `%USERPROFILE%\.gemini\GEMINI.md` |
| เฉพาะโปรเจกต์ | `<project-root>/GEMINI.md` |

## License

[CC BY-NC-SA 4.0](LICENSE)
