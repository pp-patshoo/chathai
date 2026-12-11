# ChaTHAI — Product & Technical Specification

- เวอร์ชันเอกสาร: 1.0
- สถานะ: อนุมัติแล้ว พร้อมเริ่มเฟส 0
- License: โค้ดใช้ MIT / เนื้อหาบทเรียนใช้ CC BY 4.0

---

## 0. วิธีใช้เอกสารนี้

- เอกสารนี้เป็นแหล่งข้อมูลหลักเพียงแหล่งเดียว (single source of truth) ของโปรเจกต์
- ถ้าโค้ดไม่ตรงกับ SPEC ให้ยึด SPEC เป็นหลัก แล้วแจ้งผู้ดูแล ห้ามเดาเอง
- ทุกครั้งที่เปลี่ยนพฤติกรรม รูปแบบไฟล์ หรือ API ต้องแก้ SPEC และบันทึกใน §17 Change Log
- คำว่า "ต้อง" หมายถึงข้อบังคับ ส่วนคำว่า "ควร" หมายถึงข้อแนะนำ

---

## 1. ภาพรวม

ChaTHAI (อ่านว่า "ชาไทย" มาจาก Cha + TH + AI) เป็นแอปเดสก์ท็อปสำหรับสอนเขียนโปรแกรมให้ผู้ที่ไม่มีพื้นฐาน
แอปทำงานบนเครื่องโดยไม่ใช้เซิร์ฟเวอร์ และใช้งานออฟไลน์ได้ 100%
เริ่มจากภาษา Python แล้วค่อยเพิ่ม HTML-CSS-JavaScript

### 1.1 เป้าหมายหลัก
1. ผู้เรียนเห็นไดอาแกรมไปพร้อมกับโค้ด
2. ลดภาระผู้สอนในการสอนและตรวจงาน
3. ผู้เรียนที่ไม่มีพื้นฐานเริ่มเรียนได้ง่ายและฝึกเองได้

### 1.2 ผู้ใช้
| บทบาท | ลักษณะ | สิ่งที่ทำ |
|---|---|---|
| Learner | นักศึกษามหาวิทยาลัยหรือบุคคลทั่วไป ไม่มีพื้นฐาน รอบละ 1–10 คน | อ่านบทเรียน รันโค้ด ทำแบบฝึกหัดและควิซ Export ความคืบหน้า |
| Teacher | 1 คน | แก้บทเรียน แจกบทเรียน Import ผลงานผู้เรียนมาดูความคืบหน้า |

### 1.3 สิ่งที่ไม่ทำ (Non-goals)
- ไม่มีเซิร์ฟเวอร์ ไม่มีบัญชีออนไลน์ และไม่มีระบบล็อกอิน
- ไม่เก็บคะแนน และไม่มีระบบเหรียญรางวัลหรือ Gamification
- ไม่ส่งออกคะแนนเป็น Excel, CSV หรือ PDF
- ไม่มีระบบกันโกง
- ไม่รองรับไลบรารี Python ภายนอก เช่น numpy หรือ pandas
- ไม่รองรับแท็บเล็ต จอโปรเจกเตอร์ หรือ Chromebook

---

## 2. แพลตฟอร์มและข้อจำกัด

| หัวข้อ | ข้อกำหนด |
|---|---|
| OS หลัก | Windows 11 64-bit |
| OS รอง | macOS (เฟส 4) ไม่ทำ Code Signing |
| สเปกขั้นต่ำ | RAM 4 GB, CPU ตามเกณฑ์ของ Windows 11, พื้นที่ว่าง 1 GB, จอ 1366×768 |
| เป้าหมายประสิทธิภาพ | ใช้ RAM ไม่เกิน 500 MB, เปิดแอปจนพร้อมใช้ไม่เกิน 10 วินาที, รัน print() ครั้งแรกไม่เกิน 5 วินาที (วัดบนเครื่อง RAM 4 GB) |
| อินเทอร์เน็ต | ทุกฟีเจอร์ต้องทำงานออฟไลน์ ยกเว้น electron-updater |
| งบประมาณ | 0 บาท ใช้ได้เฉพาะ dependency ที่มี License ตาม §3.1 |

---

## 3. เทคโนโลยี

| ส่วน | เครื่องมือ | License |
|---|---|---|
| ภาษา | TypeScript (strict) | Apache-2.0 |
| Desktop shell | Electron (เวอร์ชัน stable ล่าสุด ณ เฟส 0) | MIT |
| Build | electron-vite + Vite | MIT |
| Packaging | electron-builder | MIT |
| Auto-update | electron-updater (GitHub provider) | MIT |
| UI | React | MIT |
| State | Zustand | MIT |
| Python runtime | Pyodide (pin เวอร์ชันแน่นอน แล้วบันทึกไว้ใน §17) | MPL-2.0 |
| Code editor | CodeMirror 6 + @codemirror/lang-python | MIT |
| Markdown | markdown-it | MIT |
| YAML | yaml | ISC |
| Diagram | Mermaid | MIT |
| Zip (Lesson Pack) | fflate | MIT |
| Fonts | @fontsource/ibm-plex-sans-thai, @fontsource/jetbrains-mono | OFL-1.1 |
| Test | Vitest, Playwright (Electron) | MIT / Apache-2.0 |
| Lint/Format | ESLint, Prettier | MIT |
| Package manager | npm | — |
| Runtime สำหรับพัฒนา | Node.js LTS (22 ขึ้นไป) | — |

### 3.1 License ที่อนุญาตสำหรับ dependency
MIT, Apache-2.0, BSD-2/3-Clause, ISC, MPL-2.0, OFL-1.1, CC0, CC BY 4.0
ถ้าต้องใช้ License อื่น ต้องขออนุมัติก่อน

---

## 4. โครงสร้างโปรเจกต์

```text
chathai/
├─ AGENTS.md
├─ README.md
├─ LICENSE                       # MIT
├─ docs/
│  └─ SPEC.md
├─ content/                      # บทเรียนตั้งต้นที่รวมไว้ในแอป (CC BY 4.0)
│  └─ python/
│     ├─ course.yaml
│     └─ 01-print.md ...
├─ scripts/
│  ├─ copy-pyodide.mjs           # คัดลอก node_modules/pyodide → src/renderer/public/pyodide
│  └─ lint-lessons.mjs           # ตรวจรูปแบบไฟล์บทเรียนทั้งหมด
├─ src/
│  ├─ main/                      # Electron main process (Node.js)
│  │  ├─ index.ts
│  │  ├─ protocol.ts             # app:// + COOP/COEP + CSP
│  │  ├─ paths.ts                # หา root และตรวจ path
│  │  ├─ store/                  # lessons, profiles, settings, packs
│  │  ├─ ipc.ts
│  │  └─ updater.ts
│  ├─ preload/
│  │  └─ index.ts                # contextBridge → window.chathai
│  ├─ shared/                    # type และ schema ที่ใช้ร่วมกัน
│  │  ├─ types.ts
│  │  └─ lesson-format/          # parser และ validator (ใช้ทั้งแอปและสคริปต์)
│  └─ renderer/
│     ├─ index.html
│     ├─ public/pyodide/         # สร้างโดยสคริปต์ (อยู่ใน .gitignore)
│     ├─ src/
│     │  ├─ app/                 # routes และ layout
│     │  ├─ features/            # lesson, exercise, quiz, console, visualizer, teacher, profile
│     │  ├─ components/
│     │  ├─ stores/              # Zustand
│     │  ├─ i18n/strings.ts      # ข้อความ UI ภาษาอังกฤษทั้งหมด
│     │  ├─ i18n/errors-th.ts    # คำอธิบาย Error ภาษาไทย
│     │  └─ theme/tokens.css     # CSS variables
│     └─ worker/
│        ├─ python.worker.ts
│        └─ py/                  # runner.py, tracer.py, errors.py, flow.py (โหลดด้วย ?raw)
├─ tests/
│  ├─ unit/
│  ├─ py/                        # ทดสอบ helper .py ด้วย Pyodide บน Node
│  └─ e2e/
├─ electron.vite.config.ts
├─ electron-builder.yml
└─ .github/workflows/            # ci.yml, release.yml
```

---

## 5. สถาปัตยกรรม

### 5.1 Process
| Process | หน้าที่ |
|---|---|
| Main | สร้างหน้าต่าง เสิร์ฟ `app://` และอ่านเขียนไฟล์ใน root ข้อมูล (§6) เท่านั้น |
| Preload | เปิด API `window.chathai` ผ่าน contextBridge |
| Renderer | React UI ไม่มีสิทธิ์เข้าถึง Node.js |
| Python Worker | Web Worker แบบ module ที่รัน Pyodide 1 instance ถ้าค้างให้ terminate แล้วสร้างใหม่ |

### 5.2 การเสิร์ฟไฟล์และ Cross-Origin Isolation
- โหมด production: ลงทะเบียน scheme `app` เป็น `standard`, `secure`, `supportFetchAPI`, `corsEnabled` และ `stream` แล้วให้ `app://chathai/` ชี้ไปที่ output ของ renderer
- โหมด dev: ใช้ Vite dev server และตั้งค่า headers ชุดเดียวกัน
- ทุก response ต้องมี header ต่อไปนี้
  - `Cross-Origin-Opener-Policy: same-origin`
  - `Cross-Origin-Embedder-Policy: require-corp`
- ต้องได้ `self.crossOriginIsolated === true` เพื่อให้ใช้ SharedArrayBuffer ได้
- Pyodide โหลดจาก `/pyodide/` ซึ่งเป็น origin เดียวกับแอป ห้ามโหลดจาก CDN

### 5.3 ความปลอดภัย
- ต้องตั้ง `contextIsolation: true`, `nodeIntegration: false` และ `sandbox: true`
- ปิดการเปิดหน้าต่างใหม่และการ navigate ออกนอก `app://` ส่วนลิงก์ภายนอกให้เปิดด้วย `shell.openExternal` เฉพาะ `https:`
- CSP เริ่มต้น:
  `default-src 'self'; script-src 'self' 'wasm-unsafe-eval'; worker-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; font-src 'self'; connect-src 'self'`
  ถ้า Pyodide ต้องใช้สิทธิ์เพิ่ม ให้เพิ่มเท่าที่จำเป็นในเฟส 0 แล้วบันทึกใน §17
- IPC ทุกตัวต้องตรวจ argument และทุก path ต้อง resolve แล้วยังอยู่ภายใน root ข้อมูล

### 5.4 IPC API (`window.chathai`)
```ts
interface ChathaiApi {
  app: { version(): Promise<string> };
  lessons: {
    listCourses(): Promise<CourseSummary[]>;
    listLessons(courseId: string): Promise<LessonSummary[]>;
    read(courseId: string, lessonId: string): Promise<{ source: string; path: string }>;
    write(courseId: string, lessonId: string, source: string): Promise<void>;   // เฟส 3
    exportPack(courseId: string): Promise<string | null>;                     // เฟส 3 คืน path หรือ null ถ้ายกเลิก
    importPack(): Promise<ImportPackResult | null>;                            // เฟส 3
    restoreDefaults(courseId: string): Promise<void>;                          // เฟส 3
  };
  profiles: {
    list(): Promise<ProfileSummary[]>;
    create(name: string): Promise<Profile>;
    load(id: string): Promise<Profile>;
    save(profile: Profile): Promise<void>;
    export(id: string): Promise<string | null>;
    import(): Promise<ImportProfileResult[]>;      // เลือกได้หลายไฟล์
    remove(id: string): Promise<void>;
  };
  settings: { get(): Promise<Settings>; set(patch: Partial<Settings>): Promise<void> };
  teacher: { hasPin(): Promise<boolean>; setPin(pin: string): Promise<void>; verifyPin(pin: string): Promise<boolean> };
  updates: { onAvailable(cb: (v: string) => void): void; restartToUpdate(): void };
}
```

### 5.5 โปรโตคอลของ Python Worker
```ts
// Renderer → Worker
type ToWorker =
  | { type: 'init'; controlBuffer: SharedArrayBuffer; inputBuffer: SharedArrayBuffer }
  | { type: 'run'; runId: string; code: string; mode: 'interactive' | 'test'; stdin?: string; trace?: boolean }
  | { type: 'callTest'; runId: string; code: string; call: string; expected: string }
  | { type: 'flow'; runId: string; code: string };                     // เฟส 2

// Worker → Renderer
type FromWorker =
  | { type: 'ready'; pythonVersion: string; pyodideVersion: string }
  | { type: 'stdout' | 'stderr'; runId: string; text: string }
  | { type: 'inputRequest'; runId: string; prompt: string }
  | { type: 'done'; runId: string; status: 'ok' | 'error' | 'interrupted';
      error?: PyErrorInfo; result?: string; trace?: TraceStep[]; truncated?: boolean }
  | { type: 'flowResult'; runId: string; mermaid: string; nodeLines: Record<string, number[]> };

interface PyErrorInfo { type: string; message: string; line?: number; name?: string; traceback: string }
```

- **interrupt:** ใช้ `pyodide.setInterruptBuffer()` บน SharedArrayBuffer ส่วน Renderer สั่งหยุดด้วยการเขียนค่า `2` ซึ่งทำให้เกิด KeyboardInterrupt
- **input():** ใช้ `pyodide.setStdin()` ร่วมกับ `Atomics.wait` ฝั่ง Worker จะส่ง `inputRequest` แล้วรอ เมื่อผู้เรียนกด Enter ฝั่ง Renderer จะเขียน UTF-8 ลง `inputBuffer` แล้วเรียก `Atomics.notify` ถ้ากด Stop ระหว่างรอ ให้ส่งค่าพิเศษว่ายกเลิก แล้วตามด้วย KeyboardInterrupt
- **fallback:** ถ้ากด Stop แล้วไม่ได้รับ `done` ภายใน 1 วินาที ให้ `terminate()` Worker สร้างใหม่ และแสดงสถานะ "Restarting Python…"
- **การรันแต่ละครั้ง:** ใช้ globals ใหม่ (`{"__name__": "__main__"}`) และ compile โค้ดด้วยชื่อไฟล์ `<main.py>` เพื่อให้หาเลขบรรทัดได้ ส่วน traceback แสดงเฉพาะ frame ที่มาจาก `<main.py>`

---

## 6. การเก็บข้อมูล

### 6.1 Root ข้อมูล
หาจาก `app.getPath('documents')` + `/ChaTHAI/`
```text
Documents\ChaTHAI\
├─ settings.json
├─ lessons\<courseId>\course.yaml, *.md
├─ profiles\<profileId>.json
├─ exports\
└─ backups\                    # สำรองก่อน Import Lesson Pack หรือ Restore
```

### 6.2 การเปิดแอปครั้งแรก
- สร้างโฟลเดอร์ทั้งหมดที่ยังไม่มี
- คัดลอก `content/<courseId>` ไปไว้ที่ `lessons/<courseId>` **เฉพาะเมื่อยังไม่มีโฟลเดอร์ของ course นั้น**
- ห้ามเขียนทับบทเรียนที่ผู้ใช้แก้ไว้โดยอัตโนมัติ

### 6.3 settings.json
```json
{
  "schemaVersion": 1,
  "teacherPin": { "salt": "base64", "hash": "base64" },
  "lastProfileId": "uuid-or-null"
}
```
- PIN เป็นตัวเลข 4–6 หลัก เก็บเป็น hash ด้วย PBKDF2-SHA256 ผ่าน Node crypto
- ถ้าลืม PIN ให้ลบ settings.json แล้วตั้งใหม่ (ระบุไว้ในคู่มือ)

### 6.4 Profile (1 ไฟล์ต่อผู้เรียน 1 คน)
```json
{
  "schemaVersion": 1,
  "id": "uuid-v4",
  "name": "สมชาย",
  "displayName": "สมชาย",
  "createdAt": "2025-01-01T10:00:00.000Z",
  "lastActive": "2025-01-01T11:00:00.000Z",
  "preferences": { "theme": "system", "fontSize": "M" },
  "courses": {
    "python": {
      "lessons": {
        "py-03-if": {
          "status": "in_progress",
          "lastStep": 2,
          "visitedSteps": [0, 1, 2],
          "updatedAt": "…",
          "exercises": {
            "ex-if-01": {
              "passed": false,
              "failedChecks": 2,
              "hintsRevealed": 1,
              "solutionViewed": false,
              "lastCode": "n = int(input())\n…",
              "updatedAt": "…",
              "history": [
                { "at": "…", "code": "…", "result": "ok | error | interrupted | passed | failed" }
              ]
            }
          },
          "quizzes": {
            "qz-if-01": { "correct": true, "attempts": 1, "updatedAt": "…" }
          }
        }
      }
    }
  }
}
```
- `history` บันทึกทุกครั้งที่กด Run หรือ Check และเก็บไว้ไม่เกิน 10 รายการล่าสุดต่อโจทย์
- บันทึกอัตโนมัติทุกครั้งที่ Run หรือ Check เมื่อเปลี่ยนหน้า และเมื่อปิดแอป
- เขียนไฟล์แบบ atomic โดยเขียนลง `.tmp` ก่อน แล้วจึง rename ทับไฟล์เดิม
- `theme` มีค่า `system | light | dark` และ `fontSize` มีค่า `S | M | L | XL`

### 6.5 ชื่อซ้ำ
- ถ้าชื่อซ้ำกับโปรไฟล์อื่นในเครื่อง ให้ตั้ง `displayName` เป็น `ชื่อ-XXXX`
- `XXXX` คืออักษร 4 ตัวจาก `23456789ABCDEFGHJKMNPQRSTUVWXYZ` (ตัดตัวที่สับสนง่ายออก)
- ใช้ `id` (UUID) เป็นรหัสอ้างอิงภายในเสมอ

### 6.6 Export และ Import ความคืบหน้า
- ชื่อไฟล์: `<displayName>_<YYYY-MM-DD>.chathai.json` บันทึกไว้ที่ `exports\` หรือที่ที่ผู้ใช้เลือก
- โครงสร้างไฟล์:
```json
{ "format": "chathai-progress", "schemaVersion": 1, "exportedAt": "…", "appVersion": "…", "profile": { } }
```
- กติกาการ Import:
  1. มี `id` ตรงกับโปรไฟล์ในเครื่อง → merge ตาม §6.7
  2. ไม่มี `id` นี้ แต่ชื่อซ้ำ → เพิ่มเป็นโปรไฟล์ใหม่ และเติมรหัสต่อท้ายตาม §6.5
  3. ไม่ซ้ำทั้งสองอย่าง → เพิ่มเป็นโปรไฟล์ใหม่
- ไฟล์ที่ `format` ไม่ถูกต้อง หรือ `schemaVersion` ใหม่กว่าที่แอปรองรับ ต้องถูกปฏิเสธพร้อมข้อความแจ้ง

### 6.7 กติกาการ Merge
- บทเรียน แบบฝึกหัด และควิซ: รวมทุก id จากทั้งสองฝั่ง
- ค่าเดี่ยว เช่น `lastCode`, `lastStep` และ `hintsRevealed` ใช้ค่าจากฝั่งที่ `updatedAt` ใหม่กว่า
- `passed` และ `correct` ใช้ OR เพราะเมื่อเคยผ่านแล้วถือว่าผ่านตลอด
- `history` นำมารวมกัน ตัดรายการซ้ำที่มี `at` และ `code` ตรงกัน เรียงจากใหม่ไปเก่า แล้วเก็บไว้ 10 รายการ
- `visitedSteps` นำมารวมกัน แล้วคำนวณ `status` ใหม่ตาม §10

---

## 7. รูปแบบไฟล์บทเรียน

### 7.1 course.yaml
```yaml
id: python
title: พื้นฐาน Python
language: python        # python | web (เฟส 5)
description: เริ่มจาก print() จนเขียนฟังก์ชันเองได้
```

### 7.2 Front matter (บังคับทุกไฟล์)
```yaml
---
id: py-03-if            # ไม่ซ้ำภายใน course และห้ามเปลี่ยนหลังเผยแพร่
title: เงื่อนไข if-else
order: 3                # ใช้เรียงลำดับบทเรียน
---
```

### 7.3 การแบ่งขั้น
- 1 ขั้นเริ่มที่หัวข้อ `##` แต่ละหัวข้อ
- เนื้อหาก่อน `##` ตัวแรก (ถ้ามี) นับเป็นขั้นที่ 0
- หัวข้อ `###` ลงไปเป็นส่วนหนึ่งของขั้นนั้น

### 7.4 Block พิเศษ
| Block | ความหมาย |
|---|---|
| ` ```python ` | โค้ดตัวอย่างที่แสดงอย่างเดียว ไม่มีปุ่มรัน |
| ` ```python run ` | Code cell ที่แก้ได้และรันได้ มีปุ่ม Run, Stop และ Reset แต่ละ cell รันแยกกัน ไม่แชร์ตัวแปรข้าม cell |
| ` ```mermaid ` | ไดอาแกรม เรนเดอร์ด้วย Mermaid ตั้งค่า `securityLevel: 'strict'` |
| ` ```exercise ` | แบบฝึกหัด (YAML) |
| ` ```quiz ` | ควิซ (YAML) |

**exercise:**
```yaml
id: ex-if-01                 # บังคับ ไม่ซ้ำภายในบทเรียน
title: เลขคู่หรือเลขคี่      # ไม่บังคับ
prompt: |                    # บังคับ เขียนแบบ markdown ได้
  รับตัวเลขหนึ่งจำนวน ถ้าเป็นเลขคู่ให้พิมพ์ "คู่" ถ้าไม่ใช่ให้พิมพ์ "คี่"
starter: |                   # ไม่บังคับ
  n = int(input())
check:                       # ไม่บังคับ ค่าเริ่มต้นแสดงด้านล่าง
  ignoreCase: false
  ignoreAllWhitespace: false
tests:                       # บังคับ อย่างน้อย 1 ข้อ
  - input: "4"               # แบบเทียบ stdout ใส่หลายบรรทัดได้ด้วย |
    expected: "คู่"
  - call: is_even(7)         # แบบเรียกฟังก์ชัน
    expected: "False"        # Python literal ใช้ ast.literal_eval
hints:                       # แนะนำให้มี 2–3 ข้อ
  - ใช้ % หาเศษจากการหาร
solution: |                  # บังคับ
  n = int(input())
  print("คู่" if n % 2 == 0 else "คี่")
```

**quiz:**
```yaml
id: qz-if-01                 # บังคับ
type: choice                 # choice | fill
question: ผลลัพธ์ของ 7 % 2 คือเท่าไร
choices: ["0", "1", "3", "3.5"]
answer: 1                    # choice ใช้ index นับจาก 0
explain: 7 หาร 2 ได้ 3 เหลือเศษ 1
```
```yaml
id: qz-print-02
type: fill
question: คำสั่งที่ใช้แสดงข้อความบนหน้าจอคือ ____()
answer: ["print"]            # fill ใช้รายการคำตอบที่ยอมรับ ตัดช่องว่างหน้า-หลัง และไม่สนตัวพิมพ์เล็ก-ใหญ่
explain: print() ใช้แสดงผลออกทางหน้าจอ
```

### 7.5 ตัวอย่างไฟล์บทเรียนเต็ม
````markdown
---
id: py-03-if
title: เงื่อนไข if-else
order: 3
---

## เงื่อนไขคืออะไร
คอมพิวเตอร์ตัดสินใจเลือกทางเดินได้ด้วยคำสั่ง `if`

```mermaid
flowchart TD
  A[รับคะแนน] --> B{คะแนน >= 50?}
  B -- ใช่ --> C[พิมพ์ ผ่าน]
  B -- ไม่ --> D[พิมพ์ ไม่ผ่าน]
```

```python run
score = 70
if score >= 50:
    print("ผ่าน")
else:
    print("ไม่ผ่าน")
```

## ลองทำเอง
```exercise
id: ex-if-01
prompt: รับตัวเลขหนึ่งจำนวน ถ้าเป็นเลขคู่ให้พิมพ์ "คู่" ถ้าไม่ใช่ให้พิมพ์ "คี่"
starter: |
  n = int(input())
tests:
  - input: "4"
    expected: "คู่"
  - input: "7"
    expected: "คี่"
hints:
  - ใช้ตัวดำเนินการ % เพื่อหาเศษจากการหาร
  - เลขคู่คือเลขที่ n % 2 == 0
solution: |
  n = int(input())
  if n % 2 == 0:
      print("คู่")
  else:
      print("คี่")
```
````

### 7.6 การตรวจรูปแบบ (Validation)
- Parser อยู่ที่ `src/shared/lesson-format/` และใช้ร่วมกันทั้งในแอปและใน `npm run lint:lessons`
- เมื่อพบ error ต้องแจ้งชื่อไฟล์ เลขบรรทัด และสาเหตุ
- ในแอป ถ้าบทเรียนไหนผิดรูปแบบ ให้แสดงการ์ด "Lesson error" ของบทนั้นแทน โดยแอปต้องไม่ crash
- กรณีที่ถือว่าผิด: ไม่มี id หรือ id ซ้ำ, YAML ผิด, ไม่มี `tests` หรือ `solution`, `answer` อยู่นอกช่วงของ `choices`, `type` ที่ไม่รู้จัก

---

## 8. หน้าจอและ UX

### 8.1 หน้าจอ
| หน้าจอ | รายละเอียด |
|---|---|
| Welcome | เลือกชื่อจากรายการ หรือกด New Learner แล้วกรอกชื่อ |
| Course Home | รายการบทเรียนพร้อมสถานะ แสดงป้าย "Recommended" ที่บทแนะนำ (§10) และเลือกเรียนบทไหนก็ได้ |
| Lesson | แสดงแบบ Notebook ทีละขั้น มี Previous/Next และแถบความคืบหน้าของขั้น |
| Exercise | จอแยก: ซ้ายเป็นโจทย์ คำใบ้ และเฉลย ขวาเป็น Editor + Console มีปุ่ม Back to lesson |
| Settings | Theme, Font size, Export Progress, Import Progress |
| Teacher (เฟส 3) | ใส่ PIN แล้วเข้าดูแท็บ Lessons, Learners และ Packs |

### 8.2 เลย์เอาต์
- ถ้าหน้าต่างกว้างตั้งแต่ 1280 px แผงจะเรียงซ้าย-ขวา และลากปรับขนาดได้
- ถ้ากว้างน้อยกว่า 1280 px แผงจะเรียงบน-ล่าง
- ต้องใช้งานได้ครบที่ขนาด 1366×768

### 8.3 Editor และ Console
- Editor ใช้ CodeMirror 6 มีเลขบรรทัด ย่อหน้าครั้งละ 4 ช่องว่าง และกด Tab แล้วได้ 4 ช่องว่าง
- Console แสดง stdout เป็นสีปกติ และ stderr เป็นสีผิดพลาด
- เมื่อโค้ดเรียก `input()` ให้แสดงช่องพิมพ์ในบรรทัดของ Console แล้วกด Enter เพื่อส่งค่า
- แสดงสถานะ Python: Loading / Ready / Running / Restarting

### 8.4 ข้อความ UI
- ข้อความ UI ทั้งหมดเป็นภาษาอังกฤษ และต้องเก็บไว้ใน `i18n/strings.ts` ห้าม hard-code
- คำหลักที่ใช้: Run, Stop, Reset, Check, Hint, Show Solution, Previous, Next, Back to lesson, Recommended, Export Progress, Import Progress, Teacher Mode, Settings, New Learner
- เนื้อหาบทเรียน คำใบ้ คำอธิบาย Error และข้อความผลการตรวจที่ผู้เรียนอ่าน เป็นภาษาไทย

### 8.5 คีย์ลัด
| คีย์ | การทำงาน |
|---|---|
| Ctrl+Enter | Run |
| Ctrl+Shift+Enter | Check |
| Ctrl+. | Stop |
| Ctrl+= / Ctrl+- | เพิ่ม / ลดขนาดตัวอักษร |

บน macOS ใช้ Cmd แทน Ctrl

### 8.6 Theme และขนาดตัวอักษร
- Theme มี `system | light | dark` ค่าเริ่มต้นคือ `system` และจำค่าแยกตามผู้เรียน
- ขนาดตัวอักษรกำหนดที่ root font-size: S = 14px, M = 16px (ค่าเริ่มต้น), L = 18px, XL = 20px
- ทั้งแอปต้องใช้หน่วย `rem`
- Mermaid และ CodeMirror ต้องเปลี่ยนธีมตามแอป

### 8.7 Color Tokens (`theme/tokens.css`)
| Token | Light | Dark |
|---|---|---|
| --color-primary | #E8833A | #F29A55 |
| --color-primary-soft | #FCE3CC | #4A3222 |
| --color-on-primary | #3B2A1E | #1E1712 |
| --color-link | #A9521A | #F6B27A |
| --color-bg | #FFF8F0 | #1E1712 |
| --color-surface | #FFFFFF | #2A211A |
| --color-border | #F0DCC8 | #3D3027 |
| --color-text | #3B2A1E | #F5E9DD |
| --color-text-muted | #7A5C45 | #C9B29C |
| --color-success | #3F9D6B | #6FCF97 |
| --color-error | #D64545 | #FF7B7B |
| --color-warning | #C98A00 | #F2C94C |

- ห้ามใช้ตัวอักษรสีขาวบน `--color-primary`
- Font ที่ใช้: `IBM Plex Sans Thai` สำหรับ UI และเนื้อหา และ `JetBrains Mono` สำหรับโค้ด ทั้งสองฟอนต์ต้องฝังไว้ในแอป

---

## 9. การรันและตรวจโค้ด

### 9.1 โหมดการรัน
| โหมด | ใช้เมื่อ | เวลาจำกัด | input() |
|---|---|---|---|
| interactive | กด Run | ไม่จำกัด แต่กด Stop ได้ | พิมพ์โต้ตอบใน Console |
| test | กด Check | 5 วินาทีต่อ test case | ป้อนค่าจาก `tests[].input` ทีละบรรทัด ถ้าค่าหมดแล้วยังเรียก input() จะเกิด EOFError |

### 9.2 การเทียบผลลัพธ์ (stdout)
ทำ normalize ทั้ง output และ expected ก่อนเทียบ ดังนี้
1. แปลง `\r\n` เป็น `\n`
2. ตัดช่องว่างท้ายทุกบรรทัด (ค่าเริ่มต้น)
3. ตัดบรรทัดว่างท้ายข้อความ (ค่าเริ่มต้น)
4. ถ้าตั้ง `ignoreCase` ให้แปลงเป็นตัวพิมพ์เล็กทั้งหมด
5. ถ้าตั้ง `ignoreAllWhitespace` ให้ลบ whitespace ทั้งหมด

ถ้าตรวจไม่ผ่าน ให้แสดง input, expected และ output จริงของ test case แรกที่ไม่ผ่าน

### 9.3 Test แบบเรียกฟังก์ชัน
- รันโค้ดผู้เรียนก่อน แล้ว eval `call` ใน namespace เดียวกัน
- เทียบด้วย `result == ast.literal_eval(expected)`
- แสดงผลด้วย `repr()` ทั้งสองฝั่ง

### 9.4 คำใบ้และเฉลย
- กด Hint ได้ตลอด ระบบจะเปิดคำใบ้ทีละข้อ
- ปุ่ม Show Solution จะเปิดใช้ได้เมื่อ `failedChecks >= 3` **และ** เปิดคำใบ้ครบทุกข้อแล้ว
- ถ้าโจทย์ไม่มีคำใบ้ ใช้เงื่อนไข `failedChecks >= 3` อย่างเดียว
- การเปิดดูเฉลยบันทึกไว้ใน `solutionViewed` แต่ไม่มีผลต่อสถานะ passed

### 9.5 ข้อความ Error (ภาษาไทยคู่ภาษาอังกฤษ)
รูปแบบการแสดงผล: `บรรทัด {line}: {คำอธิบายภาษาไทย}` แล้วตามด้วย traceback ภาษาอังกฤษจริงในส่วนที่พับเก็บได้

| Exception | คำอธิบายภาษาไทย |
|---|---|
| SyntaxError | เขียนผิดไวยากรณ์ เช่น ลืม `:` วงเล็บหรือเครื่องหมายคำพูดไม่ครบคู่ |
| IndentationError | ย่อหน้าไม่ถูกต้อง โค้ดในบล็อกเดียวกันต้องย่อหน้าเท่ากัน (ใช้ 4 ช่องว่าง) |
| TabError | ใช้ Tab ปนกับช่องว่าง ให้ใช้ช่องว่างอย่างเดียว |
| NameError | ไม่รู้จักชื่อ `{name}` อาจสะกดผิด หรือยังไม่ได้สร้างก่อนใช้ |
| TypeError | ใช้ข้อมูลผิดชนิด เช่น นำข้อความไปบวกกับตัวเลข |
| ValueError | ค่าไม่ถูกต้องสำหรับคำสั่งนี้ เช่น `int("abc")` |
| ZeroDivisionError | หารด้วยศูนย์ไม่ได้ |
| IndexError | ตำแหน่งที่อ้างถึงเกินขนาดของ list |
| KeyError | ไม่มี key `{key}` ใน dict |
| AttributeError | ข้อมูลชนิดนี้ไม่มีคำสั่งหรือคุณสมบัติที่เรียกใช้ |
| RecursionError | ฟังก์ชันเรียกตัวเองซ้ำไม่รู้จบ |
| EOFError | โปรแกรมรอรับ input แต่ไม่มีข้อมูลให้แล้ว |
| KeyboardInterrupt (Stop) | หยุดการทำงานแล้ว |
| หมดเวลา (test) | ใช้เวลาเกิน 5 วินาที อาจมีลูปที่ไม่มีวันจบ |
| อื่น ๆ | เกิดข้อผิดพลาด `{type}` ดูรายละเอียดภาษาอังกฤษด้านล่าง |

---

## 10. ความคืบหน้า

- **การเยี่ยมชมขั้น:** เมื่อขั้นแสดงบนจอ ให้เพิ่มเลขขั้นใน `visitedSteps` และอัปเดต `lastStep`
- **สถานะบทเรียน:**
  - `completed` เมื่อทุก exercise ผ่าน (`passed`) และทุก quiz ตอบถูก (`correct`) ถ้าบทไม่มีทั้งสองอย่าง จะ completed เมื่อเปิดดูครบทุกขั้น
  - `in_progress` เมื่อมีการเปิดดูขั้นใดขั้นหนึ่งหรือมีการทำโจทย์แล้ว
  - `not_started` เมื่อยังไม่มีการทำอะไรเลย
- **บทที่แนะนำ:** บทแรกตาม `order` ที่ยังไม่ completed
- เมื่อเปิดบทเรียนเดิมอีกครั้ง ให้กลับไปที่ `lastStep`

---

## 11. Visualizer (เฟส 2)

### 11.1 Step Visualizer
- ใช้ `sys.settrace` จับ event `line`, `call`, `return` และ `exception` เฉพาะ frame จาก `<main.py>`
- แต่ละ step เก็บข้อมูลดังนี้:
```ts
interface TraceStep {
  line: number;
  event: 'line' | 'call' | 'return' | 'exception';
  stack: { func: string; locals: Record<string, VizValue> }[];
  stdoutLen: number;          // ความยาว stdout สะสม ใช้แสดง output ณ step นั้น
  returnValue?: VizValue;
}
type VizValue =
  | { kind: 'primitive'; type: string; repr: string }
  | { kind: 'list' | 'tuple'; items: VizValue[]; truncated: boolean }
  | { kind: 'dict'; entries: [VizValue, VizValue][]; truncated: boolean }
  | { kind: 'other'; type: string; repr: string };
```
- **ข้อจำกัด:** สูงสุด 1,000 step, `repr` ยาวไม่เกิน 200 ตัวอักษร, list และ dict แสดงไม่เกิน 50 รายการ และซ้อนกันลึกไม่เกิน 3 ชั้น
- ถ้าเกิน 1,000 step ให้หยุดเก็บ ตั้ง `truncated: true` แล้วแจ้งว่า "แสดงได้สูงสุด 1,000 ขั้น"
- ถ้าโค้ดมี `input()` ให้ขอค่า input ทั้งหมดก่อนเริ่ม Visualize
- **ปุ่มควบคุม:** First, Prev, Next, Last และแถบเลื่อนสำหรับเลือก step
- **การแสดงผล:** ไฮไลต์บรรทัดใน Editor และแสดงตารางตัวแปรแยกตาม frame (Call Stack) กับ output ณ step นั้น

### 11.2 Flowchart อัตโนมัติ
- แปลงโค้ดด้วย `ast` เป็น Mermaid `flowchart TD` รองรับ statement ทั่วไป, if/elif/else, for, while, def/return, break และ continue
- คืนค่า `nodeLines` ไว้จับคู่ node กับบรรทัด เพื่อไฮไลต์ node ตาม step ปัจจุบัน
- ถ้าโค้ดมีโครงสร้างที่ไม่รองรับ ให้แสดงเป็น node ข้อความธรรมดา แอปต้องไม่ crash

---

## 12. โหมดผู้สอน (เฟส 3)

- เข้าโหมดด้วย PIN ถ้ายังไม่เคยตั้ง ให้ตั้ง PIN ก่อน
- **Lessons:** แก้ markdown โดยแสดง Preview ข้าง ๆ แบบสด และ validate ก่อนบันทึก มี Exercise builder ที่เป็นฟอร์มสร้าง YAML ให้
- **Packs:**
  - Export Lesson Pack ได้ไฟล์ `.chathai-pack.zip` ที่มี `manifest.json` (`format: "chathai-lesson-pack"`, `courseId`, `createdAt`, `appVersion`) และโฟลเดอร์ course
  - Import Lesson Pack จะสำรอง course เดิมไว้ที่ `backups\<courseId>_<timestamp>\` ก่อนแทนที่
  - Restore default lessons จะสำรองไฟล์ก่อนเช่นกัน
- **Learners:** Import ไฟล์ `.chathai.json` ได้หลายไฟล์พร้อมกัน แล้วแสดงตาราง ผู้เรียน × บทเรียน ตามสถานะ คลิกเพื่อดู `lastCode` และ `history` (ไม่เกิน 10 รายการ) ของแต่ละโจทย์ได้
- ผลงานที่ Import ในโหมดผู้สอนเก็บแยกไว้ที่ `teacher\learners\` และไม่ปนกับโปรไฟล์ผู้เรียนในเครื่อง

---

## 13. การแจกจ่ายและอัปเดต (เฟส 4)

- electron-builder มี target ดังนี้
  - Windows: `nsis` (ตัวติดตั้ง) และ `portable`
  - macOS: `dmg` (unsigned)
- ใช้ electron-updater กับ GitHub Releases และใช้กับตัวติดตั้ง NSIS เท่านั้น
  - ตรวจหาอัปเดตตอนเปิดแอป ถ้าออฟไลน์ให้ข้ามโดยไม่แสดง error
  - ถ้ามีอัปเดต ให้แสดงแถบ "Update available — Restart to update"
- ไฟล์ Portable และแอปบน macOS ต้องดาวน์โหลดเวอร์ชันใหม่เอง ให้ระบุไว้ในคู่มือ
- รวม License ของ dependency ไว้ใน `THIRD_PARTY_LICENSES.txt` แบบอัตโนมัติตอน build และเปิดดูได้จากหน้า About
- GitHub Actions:
  - `ci.yml`: รัน lint, typecheck และ test ทุกครั้งที่ push หรือเปิด PR
  - `release.yml`: เมื่อ push tag `v*` ให้ build Windows และ macOS แล้วสร้าง Release
- คู่มือต้องอธิบายวิธีผ่านคำเตือน SmartScreen และ Gatekeeper

---

## 14. HTML-CSS-JavaScript (เฟส 5 ร่าง)

- เพิ่ม course ที่ `language: web` และ block ` ```html run `, ` ```css run `, ` ```js run ` รวมถึง exercise แบบ web
- แสดงผลใน `iframe` แบบ `sandbox="allow-scripts"` โดยไม่มี `allow-same-origin`
- ตรวจคำตอบด้วยการเช็ก DOM ผ่าน `postMessage` เช่น ตรวจว่ามี selector ที่กำหนด ข้อความตรงกัน หรือ style ที่คำนวณได้ตรงกัน
- ระหว่างนั้นต้องไม่แก้ส่วนของ Python ที่ทำงานอยู่แล้ว

---

## 15. แผนเฟสและเกณฑ์ผ่าน

### เฟส 0 — ทดลองเทคนิค
- [ ] โปรเจกต์ electron-vite + React + TS เปิดได้ด้วย `npm run dev`
- [ ] หน้าแรกแสดงคำว่า "ChaTHAI" ด้วยฟอนต์ IBM Plex Sans Thai ขณะปิดอินเทอร์เน็ต
- [ ] `crossOriginIsolated === true` ทั้งในโหมด dev และ build
- [ ] Pyodide โหลดจาก `/pyodide/` ขณะปิดอินเทอร์เน็ต
- [ ] `print("สวัสดี")` แสดงผลภาษาไทยถูกต้อง
- [ ] `input()` พิมพ์โต้ตอบใน Console ได้ (ถ้าทำไม่ได้ ให้เปลี่ยนไปใช้ช่อง Input แล้วบันทึกไว้ใน §17)
- [ ] Stop หยุด `while True: pass` ได้ภายใน 1 วินาที และ fallback terminate ทำงานได้
- [ ] `npm run dist:win -- --dir` แล้วเปิดแอปออฟไลน์ได้
- [ ] บันทึก RAM และเวลาเปิดแอปบนเครื่อง RAM 4 GB ไว้ใน §17

### เฟส 1 — MVP
- [ ] Welcome และโปรไฟล์ รวมถึงการจัดการชื่อซ้ำ
- [ ] Course Home พร้อมสถานะบทเรียนและบทที่แนะนำ
- [ ] Lesson viewer ที่แบ่งขั้นตาม `##` แสดง Mermaid และ Code cell ที่รันได้
- [ ] Exercise จอแยก ตรวจแบบ stdout และแบบ call ใช้คำใบ้และเฉลยตามกติกา §9.4
- [ ] Quiz แบบ choice และ fill
- [ ] Error ภาษาไทยคู่ภาษาอังกฤษ
- [ ] บันทึกอัตโนมัติ ประวัติโค้ด 10 เวอร์ชัน Export และ Import พร้อม merge
- [ ] Theme และขนาดตัวอักษร
- [ ] `npm run lint:lessons` และแปลงบทเรียนเดิมให้ครบ
- [ ] ทดลองกับผู้เรียนจริง 1 คน และทดสอบเองตามเช็กลิสต์มือใหม่ (พิมพ์ผิด ลืมย่อหน้า เขียน infinite loop)

### เฟส 2 — Visualizer: ทำตาม §11 ให้ครบ
### เฟส 3 — Teacher Mode: ทำตาม §12 ให้ครบ
### เฟส 4 — Distribution: ทำตาม §13 ให้ครบ
### เฟส 5 — Web languages: ทำตาม §14

---

## 16. การทดสอบและคุณภาพ

- **Unit (Vitest):** lesson parser และ validator, การ normalize output, การ merge โปรไฟล์, การสร้างชื่อซ้ำ, การคำนวณสถานะบทเรียนและบทที่แนะนำ
- **Python helpers:** ทดสอบ `runner.py`, `errors.py`, `tracer.py` และ `flow.py` ด้วย Pyodide บน Node
- **E2E (Playwright + Electron):** smoke test โดยเปิดแอป สร้างผู้เรียน รัน print และทำแบบฝึกหัดให้ผ่าน 1 ข้อ
- Test ต้องใช้โฟลเดอร์ชั่วคราว และห้ามแตะ `Documents\ChaTHAI` จริง

### npm scripts
| Script | หน้าที่ |
|---|---|
| `postinstall` | รัน `scripts/copy-pyodide.mjs` |
| `dev` | รันแอปในโหมดพัฒนา |
| `build` | build ทุก process |
| `typecheck` | `tsc --noEmit` ทุก project |
| `lint` | ESLint + Prettier check |
| `test` | Vitest |
| `test:py` | ทดสอบ Python helpers |
| `test:e2e` | Playwright |
| `lint:lessons` | ตรวจ `content/` หรือ path ที่ระบุ |
| `dist:win` / `dist:mac` | สร้างไฟล์ติดตั้ง |

---

## 17. Change Log และค่าที่บันทึกระหว่างพัฒนา

| วันที่ | เวอร์ชัน SPEC | รายการ |
|---|---|---|
| — | 1.0 | ฉบับแรกตามการตัดสินใจรอบ 1–2 |

ค่าที่ต้องบันทึกในเฟส 0:
- Electron version: …
- Pyodide version / Python version: …
- CSP สุดท้าย: …
- วิธีรับ input() ที่ใช้จริง: …
- RAM / เวลาเปิดแอป บนเครื่อง 4 GB: …