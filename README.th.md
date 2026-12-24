<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=venom&color=0:F87171,100:FCD34D&height=200&section=header&text=Aileron%20Protocol&fontSize=64&fontAlignY=52&fontColor=FFF7ED" width="100%" alt="Aileron Protocol" />
</p>

<div align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/Language-English_🇺🇸-f4b393?style=for-the-badge&logo=translate&logoColor=black" alt="English" /></a>
  <a href="README.th.md"><img src="https://img.shields.io/badge/Language-ภาษาไทย_🇹🇭-e8c5c8?style=for-the-badge&logo=translate&logoColor=black" alt="Thai" /></a>
</div>

<br />

<div align="center">
  <a href="https://github.com/fifidayone/aileron-protocol/releases"><img src="https://img.shields.io/badge/-v4.2.0-f87171?style=for-the-badge&logo=github&logoColor=black" alt="v4.2.0" /></a>
  <img src="https://img.shields.io/badge/-Antigravity_2.0-c3b1e1?style=for-the-badge&logo=google&logoColor=black" alt="Antigravity 2.0" />
  <img src="https://img.shields.io/badge/-Gemini_4-fcd34d?style=for-the-badge&logo=googlegemini&logoColor=black" alt="Gemini 4" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/-CC_BY--NC--SA_4.0-e2c08a?style=for-the-badge&logo=creative-commons&logoColor=black" alt="CC BY-NC-SA 4.0" /></a>
</div>

<br />

[`Aileron/GEMINI.md`](Aileron/GEMINI.md) คือชุดกฎสำหรับวางใช้งานบน Antigravity 2.0 และตระกูล **Gemini 4 / Helium** (Hydrogen, Helium, Neon, Carbon) โดยปรับจูนให้เข้ากับ **Gemini 4 Neon** เป็นพิเศษ ออกแบบให้ทำงานร่วมกับ harness ของระบบโดยไม่เขียนกฎซ้ำซ้อน รองรับครบทั้งงานทั่วไป, โหมด Orchestrator (`exit_plan_mode`), งาน `/swarm` และงานแบบ unattended (`/goal`, `/schedule`, workflows)

<br />

| หมวด | ขอบเขตที่คุม |
| :--- | :--- |
| **Scope** | ลำดับความสำคัญของคำสั่ง, การเปิดทางให้ Orchestrator (`exit_plan_mode`) และ `/swarm`, ท้วงจุดผิดตรง ๆ ก่อนลงมือ และการทำงานแบบไม่ค้างรอ input ใน `/goal` กับ `/schedule` (`NEEDS APPROVAL:` / `BLOCKED`) |
| **Safety** | ขออนุญาตก่อนลง dependency ใหม่ แก้แบบ breaking รันคำสั่งที่ทำลายของเดิม หรือทำ external side effects และห้ามทับ diff เดิมของผู้ใช้ |
| **Execution** | แยกงานอ่าน/รีวิวออกจากงานแก้ไฟล์ (อนุญาตรัน local non-mutating repro), ส่งต่อผ่าน `exit_plan_mode` เมื่ออยู่ใน plan mode, ใช้ judgment cues แทน ban list (อนุญาต broad refactor เมื่อสั่ง), อ่านโค้ดที่เกี่ยวข้องก่อน และถามยืนยันก่อนสร้าง custom subagent หรือ schedule |
| **Debug & Verify** | ไล่ repro หรือ trace ให้เห็นปัญหาก่อนแก้ revert แนวทางที่แก้ไม่ผ่าน หยุดเมื่อตันจริงแบบไม่มีสัญญาณใหม่ และรัน configured checks บนไฟล์ที่แก้ (targeted tests, typecheck, check-only lint/format หรือ scoped pre-commit โดยไม่แก้ diff อื่น) |
| **Communication** | ทำตาม strict format (`code-only`, `diff-only`, JSON) ตรงตามสั่ง ไม่เกริ่นนำ/ไม่ใส่ boilerplate บอกความไม่แน่ใจตรง ๆ ปรับความลึกและพลังให้เข้ากับโจทย์ และสรุปเฉพาะสิ่งที่แก้กับ check ที่รันจริง |

> [!NOTE]
> กฎระดับโปรเจกต์, slash commands, โปรโตคอล `/swarm` และ plan/execute (`exit_plan_mode`) สามารถ override ค่าเริ่มต้นเรื่อง workflow, verification หรือ format ได้ ยกเว้น `## Safety`

> [!TIP]
> อยากลองเวอร์ชันกระชับสุดขีดแบบจบในหน้าจอเดียว (9 ข้อ 3 หมวด) สำหรับ Gemini 4 Neon ดูได้ที่ branch [`beta`](https://github.com/fifidayone/aileron-protocol/tree/beta) (`v4.2.0-beta.1`)

## การติดตั้ง

คัดลอก [`Aileron/GEMINI.md`](Aileron/GEMINI.md) ไปวางที่:

| ขอบเขต | ตำแหน่งไฟล์ |
| :--- | :--- |
| Global (macOS / Linux) | `~/.gemini/GEMINI.md` |
| Global (Windows) | `%USERPROFILE%\.gemini\GEMINI.md` |
| เฉพาะโปรเจกต์ | `<project-root>/GEMINI.md` |

## License

[CC BY-NC-SA 4.0](LICENSE)
