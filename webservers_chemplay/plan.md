# CHEMPLAY Implementation Plan

**Produk:** CHEMPLAY  
**Tagline:** Lihat. Coba. Pahami.  
**Lokasi project:** `webservers_chemplay/`  
**Status dokumen:** Implementation plan — **jangan membangun source code sebelum Phase 0 dimulai secara sequential.**  
**Audiens:** AI Coding Agent dan tim engineering  
**Bahasa UI default:** Indonesia  
**Kurikulum awal:** SMA/MA/SMK kelas X–XII

---

## 0. Repository Inspection

### Temuan inspeksi

Repository `chemplay` saat ini **greenfield / hampir kosong**:

| Item | Status |
| --- | --- |
| Source code aplikasi | Tidak ada |
| `package.json` | Tidak ada |
| Framework | Belum dipilih |
| Database / ORM | Belum ada |
| Komponen UI | Belum ada |
| Authentication | Belum ada |
| API | Belum ada |
| Environment / `.env` | Belum ada |
| Convention existing | Hanya `README.md` berisi `# chemplay` |

**Keputusan:** tidak ada teknologi existing yang wajib dipertahankan. Stack dipilih dari nol berdasarkan kompleksitas produk, mobile-first PWA, scientific correctness, dan kemudahan eksekusi bertahap oleh AI coding agent.

**Aturan:** seluruh source code aplikasi **nanti** diletakkan di `webservers_chemplay/`. Root repository hanya berisi README dan folder project ini sampai implementasi dimulai.

---

## 1. Executive Summary

CHEMPLAY adalah platform EdTech kimia interaktif untuk siswa SMA/MA/SMK dan guru kimia. Produk **bukan** digital textbook. Nilai utamanya adalah mengubah konsep abstrak (atom, ion, pH, kesetimbangan, tumbukan) menjadi pengalaman:

**Visual → Interaktif → Bisa Dicoba → Mudah Dipahami**

Flow pembelajaran wajib:

`Phenomenon → Exploration → Visualization → Explanation → Practice → Mastery`

atau dalam bahasa aplikasi:

1. Lihat Fenomena
2. Mainkan Simulasi
3. Pahami Konsep
4. Kerjakan Tantangan
5. Kuasai Materi

Setiap konsep harus dihubungkan melalui tiga representasi:

- **Macro View** — apa yang terlihat manusia (warna, endapan, gas, suhu)
- **Particle View** — atom, molekul, ion, elektron
- **Symbolic View** — rumus, struktur, persamaan, grafik, perhitungan

### Keputusan arsitektur utama

| Keputusan | Pilihan | Alasan |
| --- | --- | --- |
| Bentuk repo aplikasi | Satu aplikasi Next.js di `webservers_chemplay/` | Satu deploy surface, route group per role, mudah dikerjakan bertahap |
| Frontend + BFF | Next.js App Router + TypeScript | SSR/PWA, student mobile + teacher/admin desktop dalam satu codebase |
| Backend terpisah NestJS | **Tidak untuk MVP** | Kompleksitas role, CMS, dan AI masih masuk akal di Route Handlers; NestJS ditunda jika throughput/domain service membesar |
| Database | PostgreSQL + Prisma | Relasi kurikulum/kelas/progress kompleks; migrasi kuat; type-safe |
| Chemistry logic | Package murni `src/lib/chemistry` tanpa React | Wajib terpisah dari UI agar scientific test independen |
| Simulation | Schema-driven engine + renderer registry | Simulasi baru = definisi + renderer, bukan rewrite sistem |
| 3D molekul | React Three Fiber, **dynamic import** | Kualitas 3D cukup, tidak membebani halaman non-3D |
| Auth | Auth.js (NextAuth v5) + Prisma adapter | RBAC student/teacher/admin/superadmin |
| Realtime | SSE dulu, WebSocket belakangan | Live classroom voting MVP cukup SSE/polling; Socket.IO di Future |
| AI | Provider abstraction (`AIProvider`) | OpenAI / Gemini / Anthropic via env, bukan hardcode |
| CMS konten | Block-based structured content di DB | Kurikulum tidak boleh hardcoded di UI |

### Unique value yang harus terasa di MVP

Bukan jumlah materi, melainkan satu alur utuh:

**Login siswa → Home → Asam & Basa → fenomena → animasi molekul → simulasi pH → titrasi → kuis → XP/progress → terlihat di dashboard guru.**

Jika alur itu tidak lengkap dan ilmiahnya tidak benar, MVP dianggap gagal.

---

## 2. Product Goals

### Goals primer

1. Membuat siswa **melihat** fenomena kimia sebelum menghafal rumus.
2. Membuat siswa **mencoba** perubahan variabel (konsentrasi, volume, suhu) dan melihat akibatnya.
3. Menghubungkan Macro ↔ Particle ↔ Symbolic dalam satu lesson.
4. Memberi guru alat mengajar visual yang bisa diproyeksikan dan di-assign.
5. Menyimpan seluruh konten di CMS agar kurikulum bisa bertambah tanpa release frontend.

### Goals sekunder

6. Gamifikasi dewasa (SMA), bukan childish: XP, level, badge, streak.
7. AI Tutor yang sadar konteks siswa, bukan chatbot generik.
8. Analytics penguasaan per topik untuk intervensi guru.
9. Performa layak di smartphone mid-range.
10. Scientific correctness yang bisa diuji otomatis.

### Non-goals MVP

- Multiplayer lab, AR, voice tutor, olympiad, marketplace simulasi
- Seluruh kurikulum X–XII terisi penuh
- Free experiment lab dengan seluruh reaksi dunia nyata
- Leaderboard antar sekolah
- Aplikasi native iOS/Android (PWA cukup)

---

## 3. Product Principles

1. **Jangan mulai dari rumus.** Mulai dari fenomena.
2. **Micro learning.** Satu card = satu ide. Bukan artikel panjang.
3. **Tiga view wajib** pada konsep inti: macro, particle, symbolic.
4. **Interaktif dulu, penjelasan kemudian.**
5. **Ilmiah benar > efek visual.** Visual mengikuti chemistry engine, bukan sebaliknya.
6. **Fun tetapi tidak kekanak-kanakan.** Target SMA.
7. **Mobile-first untuk siswa, desktop-first untuk guru/admin.**
8. **Konten dikelola CMS, bukan hardcoded.**
9. **Simulasi modular.** Tambah simulasi tanpa rewrite engine.
10. **AI hint-based saat assessment.** Jangan bocorkan jawaban.
11. **Tidak ada tombol mati / fake functionality** pada fitur yang sudah di-scope.
12. **Progress nyata.** Setiap aksi belajar mengubah mastery, XP, dan analytics guru.

### Anti-pattern yang dilarang

- Lesson berupa wall of text + rumus di atas
- `calculatePH()` di dalam komponen React
- Kurikulum di-array di frontend
- API key di client bundle
- Placeholder "coming soon" pada tombol MVP
- Simulasi yang hanya animasi tanpa model kimia

---

## 4. User Roles

| Role | Interface | Tanggung jawab |
| --- | --- | --- |
| `student` | Mobile-first PWA | Belajar, simulasi, kuis, challenge, XP, AI Tutor, join classroom |
| `teacher` | Desktop web | Classroom, assign, live present, analytics, AI Teaching Assistant |
| `admin` | Desktop web | Kelola user, sekolah, kurikulum, konten, gamifikasi, AI, laporan |
| `superadmin` | Desktop web | Semua admin + system settings, feature flags, billing/quota global |

Satu user punya **satu role primer**. Guru yang juga admin sekolah memakai role `teacher` + flag `schoolAdmin` jika diperlukan di masa depan; MVP: satu role per akun.

### Capability matrix (ringkas)

| Capability | Student | Teacher | Admin | Superadmin |
| --- | --- | --- | --- | --- |
| Belajar / simulasi / kuis | Ya | Preview | Preview | Preview |
| XP / badge / streak | Ya | Tidak | Kelola aturan | Kelola aturan |
| Join classroom | Ya | Buat/kelola | Kelola semua | Ya |
| Assign tugas | Tidak | Ya (kelas sendiri) | Ya | Ya |
| CMS kurikulum | Tidak | Pilih/assign existing | CRUD | CRUD |
| User & school | Tidak | Siswa di kelasnya | CRUD | CRUD |
| AI config / quota | Pakai | Pakai + insight | Konfigurasi | Konfigurasi |
| System settings | Tidak | Tidak | Terbatas | Ya |

---

## 5. User Journey

### 5.1 Siswa — first session (demo acceptance)

```
Login (Raka Pratama)
  → Beranda: "Halo, Raka!" + XP + streak
  → Continue / kategori Asam Basa
  → Lesson: fenomena dua larutan
  → Campur (simulasi) → warna indikator + pH berubah
  → Particle view: H⁺ + OH⁻ → H₂O
  → Symbolic: HCl + NaOH → NaCl + H₂O
  → Molecular animation H₂O
  → Titration experiment
  → Kuis 5–10 soal + penjelasan
  → +XP, progress topic naik
  → Profil menampilkan mastery Asam Basa
```

### 5.2 Siswa — harian

```
Buka PWA → Daily Challenge → +XP
  → Lanjut lesson terakhir
  → Tanya AI Tutor (hint / analogi)
  → Cek streak
```

### 5.3 Guru — persiapan mengajar

```
Login (Bu Anisa)
  → Dashboard: 1 kelas, mastery, tugas
  → Buka classroom XI IPA 1
  → Assign topic Asam & Basa + kuis
  → (opsional) generate lesson plan 45 menit via AI
  → Presentasi simulasi fullscreen
```

### 5.4 Guru — setelah siswa belajar

```
Dashboard
  → Topic needing attention
  → Detail siswa Raka: quiz score, mastery, waktu
  → Assign challenge "Neutralize The Solution" ke siswa yang lemah
```

### 5.5 Admin

```
Login admin
  → Seed/CRUD topic, lesson blocks, simulasi, soal
  → Kelola sekolah demo, user, badge, AI provider
```

---

## 6. Information Architecture

### 6.1 Student (mobile)

```
/                          landing / redirect by role
/login
/register                  opsional; MVP boleh invite-only
/(student)/beranda
/(student)/eksperimen
/(student)/eksperimen/[slug]
/(student)/materi
/(student)/materi/[topicSlug]
/(student)/materi/[topicSlug]/[lessonSlug]
/(student)/materi/[topicSlug]/animasi
/(student)/materi/[topicSlug]/simulasi/[simSlug]
/(student)/kuis
/(student)/kuis/[quizId]
/(student)/challenge/[challengeId]
/(student)/profil
/(student)/lab
/(student)/tabel-periodik          post-MVP / phase lanjutan
/(student)/atom-builder            post-MVP
/(student)/kimia-di-sekitar-kita   post-MVP
/(student)/ai-tutor
```

Bottom nav tetap 5 item: **Beranda · Eksperimen · Materi · Kuis · Profil**. Lab, AI Tutor, Periodic Table diakses dari dalam home/materi/eksperimen, bukan menambah tab.

### 6.2 Teacher (desktop)

```
/(teacher)/dashboard
/(teacher)/kelas
/(teacher)/kelas/[classroomId]
/(teacher)/kelas/[classroomId]/siswa/[studentId]
/(teacher)/siswa
/(teacher)/tugas
/(teacher)/tugas/baru
/(teacher)/materi
/(teacher)/simulasi
/(teacher)/simulasi/[slug]/present   live / projector
/(teacher)/laporan
/(teacher)/pengaturan
/(teacher)/ai-assistant
```

### 6.3 Admin (desktop)

```
/(admin)/overview
/(admin)/users
/(admin)/schools
/(admin)/teachers
/(admin)/students
/(admin)/curriculum
/(admin)/topics
/(admin)/lessons/[id]/editor
/(admin)/simulations
/(admin)/experiments
/(admin)/molecules
/(admin)/elements
/(admin)/quizzes
/(admin)/challenges
/(admin)/gamification
/(admin)/notifications
/(admin)/ai-settings
/(admin)/reports
/(admin)/settings
```

### 6.4 Shared

```
/api/*                     Route Handlers
/offline                   PWA offline shell
```

---

## 7. Feature Breakdown

Legenda prioritas: **P0 = MVP wajib**, **P1 = segera setelah MVP**, **P2 = future**.

| Domain | Fitur | Prioritas | Depends on |
| --- | --- | --- | --- |
| Auth | Login/logout, session, RBAC | P0 | Foundation |
| User | Profile siswa/guru, avatar | P0 | Auth |
| School | School + membership | P0 | Auth |
| Curriculum | Grade → Subject → Topic → Lesson → Blocks | P0 | DB |
| Student Home | Greeting, progress, continue, daily challenge, streak | P0 | Progress, XP |
| Lesson Player | Micro cards, 3-view, fenomena dulu | P0 | Curriculum, Chemistry |
| Acid-Base Sim | pH, konsentrasi, indikator, ion | P0 | Chemistry Engine |
| Titration Sim | Buret, flask, kurva pH | P0 | Chemistry Engine |
| Molecular Viewer | 2D/3D H₂O dll, rotate/zoom/label | P0 | Molecule data |
| Quiz | MCQ + TF dulu; matching/numeric P1 | P0/P1 | Questions |
| XP/Level/Badge/Streak | Transaksi XP, level SMA-tone | P0 | User |
| Progress/Mastery | Per topic, rekomendasi next | P0 | Lesson, Quiz |
| Classroom | Join code, roster, assign | P0 | Users |
| Teacher Dashboard | KPI, class progress, attention topics | P0 | Progress, Assignments |
| Admin CMS | Topic/lesson/quiz/sim CRUD minimal | P0 | Curriculum |
| AI Tutor | Context-aware, hint, "cara lain" | P0 basic | Lesson, Progress |
| AI Teaching Assistant | Lesson plan 45 menit + insight | P1 | AI, Analytics |
| Notification in-app | Assignment, streak, daily | P1 | User |
| PWA | Install, offline shell, cache lesson text | P0 akhir | App shell |
| Gas / Rate / Eq / Electrochem sims | Modular plugins | P1 | Sim Engine |
| Virtual Lab full | Equipment, shelf, free mix | P1 | Reaction DB |
| Reaction Sandbox | A + B → hasil 3-view | P1 | Reaction DB |
| Periodic Table + combo | Filter, Na+Cl ionic | P1 | Elements |
| Atom Builder | p/n/e realtime | P1 | Elements |
| Chemistry Around Us | Case → konsep | P1 | Lessons |
| Live Classroom + voting | Projector + realtime | P1/P2 | Sim, Classroom |
| Push + email | OS push, email assignment | P2 | Notification |
| Adaptive learning | Personalized path | P2 | Analytics |

---

## 8. Student Application

**Bentuk:** mobile-first responsive web / PWA. Breakpoint desain utama **375px**, naik ke tablet/desktop.

### 8.1 App shell

- Dark / gradient chemistry background, content card kontras tinggi
- Header: sapaan atau judul halaman + streak api + XP chip
- Bottom navigation 5 ikon, target sentuh ≥ 44px
- Safe-area inset untuk iOS PWA
- AI Tutor sebagai FAB kontekstual (tidak di bottom nav)

### 8.2 Beranda — komponen wajib

| Komponen | Data | Perilaku |
| --- | --- | --- |
| Greeting | `profiles.displayName` | `Halo, {name}!` |
| Learning Progress | level, XP, percent-to-next, overall completion | Progress bar + label Level |
| Quick Experiment | 1 eksperimen/simulasi featured | CTA langsung ke sim |
| Popular Categories | topics flagged `isFeatured` | Horizontal chips: Atom, Ikatan, Asam Basa, Gas, Reaksi, Kuis |
| Continue Learning | last `learning_progress` | `Asam & Basa — 75%` + play |
| Daily Challenge | challenge harian aktif | `Selesaikan 10 soal` `+50 XP` |
| Learning Streak | `streaks.currentCount` | `7 Hari` |

Empty/error/loading state wajib untuk setiap card.

### 8.3 Materi

- Daftar topic dari CMS, filter grade
- Topic detail: mode tabs **Ringkasan · Animasi · Simulasi · Eksperimen · Latihan · Challenge**
- Lesson player: stack of learning cards, satu ide per card, swipe/next
- Setiap card type: `phenomenon | objective | concept | animation | molecule | simulation | experiment | example | quiz | challenge | reflection | equation | callout`

### 8.4 Eksperimen

- Grid eksperimen + simulasi yang published
- Entry ke Acid-Base, Titration (MVP), kemudian lab lain
- Guided vs Free (Free = P1)

### 8.5 Kuis

- Daftar kuis assigned + kuis mandiri per topic
- Player: progress `Soal 3/10`, opsi besar, feedback + penjelasan, XP
- Jangan hanya benar/salah

### 8.6 Profil

- Avatar, sekolah, kelas, level, XP, streak
- Badge grid
- Mastery bar per topic
- Recommended next lesson
- Completed topics count

---

## 9. Teacher Application

**Bentuk:** desktop-responsive, **light theme** bersih.

### Sidebar

Dashboard · Kelas Saya · Siswa · Tugas & Kuis · Materi · Simulasi · Laporan · Pengaturan

### Dashboard KPI

- Jumlah kelas aktif
- Jumlah siswa
- Rata-rata penguasaan
- Persentase tugas selesai
- Class progress bars
- Recent activity feed
- Topics needing attention (mastery rendah + jumlah siswa struggling)

### Classroom

- Buat kelas, generate join code, invite
- Assign topic / quiz / challenge dengan due date
- Monitor submission & mastery
- Buka simulasi **Present Mode** (fullscreen projector)
- Detail siswa: timeline aktivitas, skor, miskonsepsi flag

### AI Teaching Assistant (P1, hook P0)

- Prompt: "Buat pembelajaran 45 menit mengenai ikatan kovalen untuk kelas X"
- Output terstruktur, guru edit sebelum publish/assign
- Insight: "8 siswa belum memahami konsep mol" + rekomendasi challenge

---

## 10. Admin Application

Light desktop CMS. MVP **harus** bisa mengelola konten demo tanpa SQL manual.

### Modul MVP

- Overview (counts)
- Users / Teachers / Students / Schools
- Curriculum tree
- Topic & Lesson block editor
- Simulations (metadata + JSON config)
- Quizzes & question bank
- Challenges
- Molecules (dataset awal)
- Gamification rules (level threshold, badge)
- AI settings (provider, model, quota)
- System settings (app name, feature flags)

### Modul P1

- Experiments step editor
- Elements full CMS
- Notifications composer
- Reports lengkap
- Reaction rule editor

Editor lesson: **block-based**. Setiap block punya `type`, `payload` JSON, `order`, `learningObjectiveId` opsional.

---

## 11. Learning Engine

Learning Engine mengatur **urutan pengalaman**, bukan menghitung kimia.

### 11.1 Pedagogy contract

Setiap lesson inti (terutama Asam & Basa) wajib punya sekuens:

1. `phenomenon` — dua larutan / gejala nyata
2. `explore` — siswa mengubah sesuatu
3. `macro` — observasi indra
4. `particle` — ion/molekul
5. `symbolic` — persamaan + rumus
6. `practice` — kuis pendek
7. `mastery` — challenge / reflection

Dilarang membuka lesson dengan persamaan sebagai block pertama untuk topik konseptual.

### 11.2 Model konten

```
Curriculum
  Grade (X, XI, XII)
    Subject (Kimia)
      Topic (Asam & Basa)
        Lesson (Pengantar pH)
          LessonSection / ContentBlock[]
        Lesson (Titrasi)
        Linked Simulation[]
        Linked Experiment[]
        Linked Quiz[]
        Linked Challenge[]
```

### 11.3 Progress calculation

Per lesson:

- `started` saat card pertama dibuka
- `completionPercent` = weighted activities (baca card, jalankan sim, selesai kuis)
- `completed` jika threshold terpenuhi (default 80% activity + kuis lulus jika ada)

Per topic mastery (0–100):

```
mastery = 0.25*lessonCompletion
        + 0.25*simulationCompletion
        + 0.30*bestQuizScore
        + 0.20*challengeScore
```

Bobot disimpan di `system_settings` / `mastery_policies`, bukan hardcoded di UI.

### 11.4 Recommendation

`Recommended Next Lesson` = topic dengan mastery terendah yang prasyaratnya sudah ≥ 50%, fallback ke urutan kurikulum.

---

## 12. Chemistry Engine

**Ini adalah jantung ilmiah produk.** Tidak boleh ada rumus kimia di komponen UI.

### 12.1 Lokasi

```
src/lib/chemistry/
  index.ts
  units.ts
  constants.ts
  ph.ts
  titration.ts
  gas.ts
  kinetics.ts
  equilibrium.ts
  electrochemistry.ts
  stoichiometry.ts
  solutions.ts
  reactions/
    types.ts
    matcher.ts
    catalog.ts
  indicators.ts
  atoms.ts
  molecules.ts
  validation.ts
```

Nanti bisa diekstrak ke `packages/chemistry-core` tanpa mengubah API.

### 12.2 Aturan desain

- Pure functions, deterministik, no I/O
- Input/output bertipe ketat (Zod + TypeScript)
- Satuan SI internal; konversi di boundary
- Error domain: `InvalidConcentration`, `IncompatibleUnits`, `NoReaction`, dll.
- UI hanya menampilkan `result.macro`, `result.particles`, `result.symbolic`

### 12.3 API publik (MVP)

```ts
calculatePH(input: {
  species: AcidBaseSpecies[];
  volumeL: number;
}): PHResult

mixSolutions(a: Solution, b: Solution): MixResult

titrationPoint(input: {
  analyte: Solution;
  titrant: Solution;
  titrantVolumeL: number;
  indicatorId?: string;
}): TitrationPoint

titrationCurve(input: TitrationInput, steps?: number): TitrationPoint[]

predictReaction(a: ChemicalId, b: ChemicalId, ctx: ReactionContext): ReactionOutcome

formatEquation(outcome: ReactionOutcome): SymbolicEquation

atomFromParticles(p: number, n: number, e: number): AtomInfo
```

### 12.4 pH — requirement ilmiah MVP

Dukung dulu:

- Strong acid / strong base (HCl, NaOH, HNO₃, KOH)
- Water autoionization untuk larutan sangat encer
- Campuran netralisasi strong–strong
- Indikator: fenolftalein, metil jingga, bromotimol biru (warna vs rentang pH)

Contoh acceptance:

- 0.10 M HCl → pH = 1.00 ± 0.02
- 0.10 M NaOH → pH = 13.00 ± 0.02
- volume ekivalen HCl 25.00 mL 0.10 M + NaOH 0.10 M → 25.00 mL, pH ≈ 7.00

Weak acid / buffer / hidrolisis: **P1**, tetapi tipe sudah disiapkan.

### 12.5 Reaction outcome

```ts
type ReactionOutcome =
  | {
      type: "reaction";
      products: Product[];
      macro: MacroObservation; // color, precipitate, gas, heat, pH
      particles: ParticleSpecies[];
      symbolic: { molecular: string; ionic?: string; netIonic?: string };
    }
  | { type: "no_observable_reaction"; reason: string };
```

Free lab dan sandbox **wajib** memakai `predictReaction`. Tidak boleh if-else di UI.

---

## 13. Simulation Engine

### 13.1 Tujuan

Developer menambah simulasi baru tanpa menulis ulang state, control, atau analytics.

### 13.2 Schema-driven definition

```ts
type SimulationDefinition = {
  slug: string;
  title: string;
  topicSlugs: string[];
  learningObjectives: string[];
  variables: VariableDef[];      // id, type, unit, min, max, step, default
  controls: ControlDef[];        // slider, select, toggle, numeric
  visuals: VisualDef[];          // beaker, particles, graph, burette, flask
  rules: RuleRef[];              // chemistry engine function keys
  outputs: OutputDef[];          // pH, color, equation, ionCounts
  views: Array<"macro" | "particle" | "symbolic">;
  assets?: AssetRef[];
};
```

Disimpan di `simulations` + `simulation_configs` (JSON).  
Renderer registry:

```
src/features/simulations/renderers/
  beaker-color.tsx
  particle-box.tsx
  ph-meter.tsx
  ph-curve.tsx
  burette-flask.tsx
  equation-panel.tsx
```

Engine runtime:

```
loadDefinition(slug)
  → hydrate state from variables
  → onControlChange → chemistryEngine.compute(rule, state)
  → emit SimulationFrame { macro, particle, symbolic, outputs }
  → renderers subscribe
  → analytics: simulation_started / variable_changed / simulation_completed
```

### 13.3 Simulasi MVP

#### Acid Base Simulator

- Variabel: substance, concentration, volume, indicator
- Output: warna, pH, daftar ion, persamaan
- Siswa mengubah konsentrasi/volume tanpa reload

#### Titration Simulator

- Titrant, analyte, molaritas, volume (slider mL)
- Visual: buret, erlenmeyer, pH meter, skala warna, kurva pH
- Kontrol: Reset, Mulai, Auto Titrasi, toggle Tampilan Molekul

### 13.4 Simulasi P1 (plugin, definisi sudah dirancang)

| Sim | Variabel | Visual |
| --- | --- | --- |
| Gas | T, P, V, n | Gerak partikel, PV=nRT muncul **setelah** eksplorasi |
| Reaction Rate | T, konsentrasi, luas permukaan, katalis | Tumbukan sukses/gagal |
| Equilibrium | konsentrasi awal, K | maju/mundur, kondisi setimbang |
| Electrochemistry | elektroda, konsentrasi | anode/katode, aliran e⁻, voltase |

### 13.5 Present Mode

Query `?present=1`: sembunyikan nav siswa, kontrol besar, kontras projector. Dipakai guru. Realtime voting = P1.

---

## 14. Virtual Laboratory

**MVP:** Guided Titration sebagai eksperimen dalam modul Asam & Basa (bukan full sandbox).  
**P1:** My Lab lengkap.

### 14.1 My Lab (P1)

**Equipment:** tabung reaksi, gelas kimia, labu, gelas ukur, pipet, buret, termometer, neraca, bunsen.

**Chemical shelf awal:** HCl, NaOH, NaCl, AgNO₃, CuSO₄, Fe, Zn, H₂O.

Aksi: pilih alat → drag zat → set volume & konsentrasi → campur / panaskan → observasi.

Hasil hanya dari chemistry engine: perubahan warna, endapan, gas, suhu, pH.

### 14.2 Guided Experiment

- Objective, langkah (`experiment_steps`), validasi per step
- Hint jika langkah salah
- Completion → XP + progress

### 14.3 Free Experiment

- Campur bebas
- Tetap `predictReaction`
- Jika tidak ada reaksi: **No observable reaction** + alasan singkat
- Safety copy: "simulasi edukatif, bukan prosedur lab nyata"

### 14.4 Risiko

Kombinatorial reaksi. Mitigasi: katalog terbatas + matcher generik (acid-base, precipitation table, single displacement series) + fallback `no_observable_reaction`. Jangan klaim lengkap.

---

## 15. Molecular Visualization

### Komponen `MolecularViewer`

Props:

```ts
{
  moleculeId: string;
  mode?: "2d" | "3d";
  showLabels?: boolean;
  showBonds?: boolean;
  highlightAtomIds?: string[];
  playing?: boolean;
  className?: string;
}
```

Interaksi: rotate, zoom, label, highlight, show bond, play animation (getar ikatan sederhana).

Molekul awal: H₂O, CO₂, CH₄, NH₃, NaCl, HCl.

### Teknologi

- **3D:** `@react-three/fiber` + `@react-three/drei`, dynamic `import()`
- **2D:** SVG structural formula dari data ikatan (bukan screenshot)
- Data molekul: `molecules.structureJson` (atoms, bonds, positions)
- Jangan load Three.js di Beranda / Kuis / Dashboard

### Performa mobile

- Max ~30 atom untuk MVP
- DPR cap 2
- `frameloop="demand"` saat idle
- Fallback otomatis ke 2D jika WebGL gagal
- `prefers-reduced-motion` → static 2D

---

## 16. AI Architecture

### 16.1 Prinsip

Bukan chatbot umum. Setiap request membawa **learning context**:

```ts
type AITutorContext = {
  userId: string;
  role: "student" | "teacher";
  classroomId?: string;
  topicId?: string;
  lessonId?: string;
  simulationSlug?: string;
  simulationState?: Record<string, unknown>;
  mastery?: Record<string, number>;
  recentQuizMisses?: { questionId: string; misconceptionTag?: string }[];
  assessmentMode: boolean;
  explainMode?: "animation" | "analogy" | "experiment" | "simple" | "deeper";
};
```

### 16.2 Fitur siswa

- Jelaskan konsep, analogi, contoh, hint, kuis mini, jelaskan kesalahan
- Tombol **Jelaskan dengan Cara Lain**: Animasi / Analogi / Eksperimen / Sederhana / Lebih Dalam
- Assessment mode: hanya hint berjenjang

```
Hint 1 → konsep
Hint 2 → arah penyelesaian
Hint 3 → contoh mirip
Solution → hanya jika diizinkan (bukan kuis/challenge graded)
```

### 16.3 Fitur guru (P1)

- Generate RPP 45 menit terstruktur
- Insight kelas dari analytics + rekomendasi assignment

### 16.4 Provider abstraction

```
src/lib/ai/
  types.ts
  provider.ts          // interface
  providers/openai.ts
  providers/gemini.ts
  providers/anthropic.ts
  factory.ts           // from env + admin config
  prompts/
    tutor.ts
    hints.ts
    teacherPlan.ts
  safety.ts
  usage.ts
```

```ts
interface AIProvider {
  id: "openai" | "gemini" | "anthropic";
  complete(req: AIRequest): Promise<AIResponse>;
}
```

Tidak ada import provider langsung dari feature UI.

### 16.5 Safety & cost

- Rate limit per user / role
- Daily token quota (admin configurable)
- Log `ai_conversations`, `ai_messages`, `ai_usage` (tokens in/out, cost estimate, model)
- System prompt: jangan berikan jawaban graded; jangan prosedur berbahaya; bahasa sesuai jenjang
- Output terstruktur JSON untuk hint / lesson plan agar UI bisa render card, bukan markdown liar saja
- Kill switch feature flag `ai.enabled`

### 16.6 MVP AI Tutor

- Satu panel chat kontekstual
- Mode explain + 5 tombol cara lain
- Hint mode pada kuis (3 tingkat)
- Satu provider aktif via env (default OpenAI, fallback Gemini)
- Tanpa voice, tanpa generate simulasi baru

---

## 17. Gamification System

Tone: **SMA, kompetitif-sehat, tidak childish.**

### XP

Sumber (nilai awal, bisa diubah admin):

| Aksi | XP |
| --- | --- |
| Selesai learning card set | +10 |
| Selesai simulasi (interact ≥ 1 variabel) | +20 |
| Kuis benar | +10 / soal |
| Kuis sempurna | bonus +30 |
| Daily challenge | +50 |
| Challenge problem | +40–80 |
| Streak 7 hari | +25 |

Semua lewat `xp_transactions` (idempotent `sourceType + sourceId + userId`).

### Level

| Level | Nama | XP kumulatif (awal) |
| --- | --- | --- |
| 1 | Curious Student | 0 |
| 2 | Explorer | 200 |
| 3 | Experimenter | 600 |
| 4 | Chemist | 1200 |
| 5 | Master Chemist | 2500 |

Nama & threshold di tabel `levels`, bukan hardcoded.

### Badge contoh MVP

- First Drop (simulasi pertama)
- Neutralizer (selesai challenge pH=7)
- Streak 7
- Asam Basa Initiate (mastery topic ≥ 70%)

### Streak

- Aktivitas belajar valid ≥ 1 / hari timezone sekolah
- Notifikasi P1: "Streak kamu hampir terputus"

### Daily Challenge

Satu challenge global atau per grade per hari. Reset 00:00 timezone `Asia/Jakarta`.

---

## 18. Curriculum Architecture

### Hierarki

```
curriculums (Kurikulum Nasional SMA Kimia)
  grades (X, XI, XII)
    subjects (Kimia)
      topics
        lessons
          lesson_sections / content_blocks
        topic_simulations
        topic_experiments
        topic_quizzes
        topic_challenges
```

### Materi awal (struktur CMS, konten penuh bertahap)

**Fundamental:** Struktur Atom, Sistem Periodik, Konfigurasi Elektron, Ikatan Kimia, Stoikiometri  
**Physical:** Termokimia, Laju Reaksi, Kesetimbangan, Larutan, Asam Basa, Hidrolisis, Buffer  
**Applied:** Redoks, Elektrokimia, Hidrokarbon, Kimia Organik, Polimer, Kimia Lingkungan

**Konten lengkap MVP hanya: Asam & Basa** (beberapa lesson + sim + kuis + challenge). Topic lain boleh berupa shell published=false atau coming-in-curriculum tanpa CTA palsu.

### Asam & Basa — outline lesson MVP

1. Fenomena: dua larutan + indikator
2. Apa yang terasa / terlihat (macro)
3. Ion H⁺ dan OH⁻ (particle)
4. pH sebagai skala
5. Netralisasi (baru persamaan)
6. Animasi H₂O
7. Simulasi pH
8. Titrasi guided
9. Latihan kuis
10. Challenge Neutralize The Solution
11. Reflection

---

## 19. Database Schema

PostgreSQL. UUID PK. `createdAt` / `updatedAt` di semua tabel. Soft delete `deletedAt` untuk konten & user.

### 19.1 Identitas & organisasi

**users**  
`id`, `email` unique, `passwordHash`, `role` enum (`student|teacher|admin|superadmin`), `status` (`active|invited|disabled`), `emailVerifiedAt`, `lastLoginAt`

**profiles**  
`userId` unique, `displayName`, `avatarUrl`, `gradeLabel`, `bio`

**schools**  
`id`, `name`, `city`, `type` (`SMA|MA|SMK`), `timezone` default `Asia/Jakarta`

**school_memberships**  
`schoolId`, `userId`, `membershipRole` (`student|teacher|school_admin`)

**classrooms**  
`id`, `schoolId`, `teacherId`, `name`, `gradeId`, `joinCode` unique, `isActive`

**classroom_students**  
`classroomId`, `studentId`, `joinedAt`, unique pair

### 19.2 Kurikulum & konten

**curriculums** `id`, `name`, `code`, `isDefault`  
**grades** `id`, `curriculumId`, `code` (`X|XI|XII`), `name`, `sortOrder`  
**subjects** `id`, `gradeId`, `name`, `slug`  
**topics** `id`, `subjectId`, `slug`, `title`, `description`, `category` (`fundamental|physical|applied`), `coverUrl`, `isFeatured`, `sortOrder`, `publishedAt`  
**lessons** `id`, `topicId`, `slug`, `title`, `estimatedMinutes`, `sortOrder`, `publishedAt`  
**lesson_sections** `id`, `lessonId`, `title`, `sortOrder`  
**content_blocks** `id`, `lessonId`, `sectionId?`, `type`, `payload` jsonb, `sortOrder`  
**media_assets** `id`, `storageKey`, `mime`, `width`, `height`, `bytes`

**simulations** `id`, `slug`, `title`, `engineKey`, `publishedAt`  
**simulation_configs** `id`, `simulationId`, `version`, `definition` jsonb, `isActive`  
**experiments** `id`, `slug`, `title`, `mode` (`guided|free_template`), `simulationId?`  
**experiment_steps** `id`, `experimentId`, `order`, `instruction`, `expectedAction` jsonb, `hint`

**chemicals** `id`, `formula`, `name`, `state`, `hazardLevel`  
**chemical_properties** `id`, `chemicalId`, `molarMass`, `colorHex`, `isStrongAcid`, `isStrongBase`, `ka`, `kb`, extra jsonb  
**chemical_reactions** `id`, `reactantSignature`, `products` jsonb, `macro` jsonb, `particle` jsonb, `symbolic` jsonb, `isObservable`  
**molecules** `id`, `formula`, `name`, `structureJson`, `previewUrl`  
**elements** `id`, `symbol`, `atomicNumber` unique, `atomicMass`, `category`, `period`, `groupNo`, `electronConfig`, `valenceElectrons`, `shells` jsonb

### 19.3 Asesmen

**quizzes** `id`, `topicId?`, `title`, `type` (`practice|graded|daily`), `timeLimitSec?`, `xpReward`  
**questions** `id`, `quizId?` (bank boleh null), `type` (`mcq|true_false|matching|numeric|short_answer`), `stem`, `stemBlocks` jsonb, `explanation`, `misconceptionTag`, `imageAssetId?`, `moleculeId?`, `equation?`  
**question_options** `id`, `questionId`, `label`, `body`, `isCorrect`, `sortOrder`  
**quiz_attempts** `id`, `quizId`, `userId`, `startedAt`, `completedAt`, `score`, `xpAwarded`  
**answers** `id`, `attemptId`, `questionId`, `payload` jsonb, `isCorrect`, `timeMs`

**challenges** `id`, `slug`, `title`, `objective`, `conditions` jsonb, `resources` jsonb, `maxAttempts`, `scoring` jsonb, `xpReward`  
**challenge_attempts** `id`, `challengeId`, `userId`, `attemptNo`, `state` jsonb, `score`, `status` (`in_progress|passed|failed`)

### 19.4 Progress & gamifikasi

**learning_progress** `userId`, `lessonId`, `status`, `percent`, `lastBlockId`, `completedAt`, unique (`userId`,`lessonId`)  
**topic_mastery** `userId`, `topicId`, `score`, `updatedAt`, unique pair  
**xp_transactions** `id`, `userId`, `amount`, `sourceType`, `sourceId`, `idempotencyKey` unique  
**levels** `id`, `level`, `name`, `minXp`  
**badges** `id`, `code`, `name`, `description`, `icon`, `criteria` jsonb  
**user_badges** `userId`, `badgeId`, `earnedAt`  
**streaks** `userId` unique, `currentCount`, `longestCount`, `lastActivityDate`  
**daily_challenge_assignments** `id`, `date`, `quizId` atau `challengeId`, `gradeId?`

### 19.5 Classroom & tugas

**assignments** `id`, `classroomId`, `createdById`, `type` (`topic|quiz|challenge|lesson`), `targetId`, `dueAt`, `title`  
**assignment_submissions** `id`, `assignmentId`, `studentId`, `status`, `score`, `submittedAt`, `payload` jsonb

### 19.6 AI, notifikasi, analitik, sistem

**ai_conversations** `id`, `userId`, `context` jsonb  
**ai_messages** `id`, `conversationId`, `role`, `content`, `explainMode?`  
**ai_usage** `id`, `userId`, `provider`, `model`, `tokensIn`, `tokensOut`, `feature`, `createdAt`  
**ai_settings** singleton/json: provider, model, dailyLimit, feature flags

**notifications** `id`, `userId`, `type`, `title`, `body`, `data` jsonb, `readAt`  
**push_subscriptions** `userId`, `endpoint`, `keys`  
**email_outbox** `id`, `to`, `template`, `payload`, `sentAt`, `error`

**analytics_events** `id`, `userId?`, `name`, `properties` jsonb, `createdAt`  
**activity_logs** `id`, `actorId`, `action`, `entityType`, `entityId`, `metadata` jsonb, `ip`

**system_settings** `key` unique, `value` jsonb  
**feature_flags** `key`, `enabled`, `audience` jsonb

**live_sessions** (P1) `id`, `classroomId`, `simulationSlug`, `state` jsonb, `isActive`  
**live_votes** (P1) `sessionId`, `userId`, `choice`

### 19.7 Relasi penting

```
users 1—1 profiles
users N—N schools via school_memberships
teacher 1—N classrooms
classrooms N—N students via classroom_students
curriculum 1—N grades 1—N subjects 1—N topics 1—N lessons 1—N content_blocks
topics 1—N quizzes / challenges / simulations
users 1—N quiz_attempts 1—N answers
users 1—N xp_transactions
users 1—N learning_progress
users 1—N topic_mastery
classrooms 1—N assignments 1—N submissions
users 1—N ai_conversations 1—N ai_messages
simulations 1—N simulation_configs
chemicals 1—1 chemical_properties
```

### 19.8 Index yang wajib

- `users.email`
- `classrooms.joinCode`
- `topics.slug`, `lessons.slug`
- `learning_progress (userId, lessonId)`
- `topic_mastery (userId, topicId)`
- `analytics_events (name, createdAt)`
- `xp_transactions.idempotencyKey`
- `quiz_attempts (userId, quizId, createdAt)`

---

## 20. API Architecture

Next.js Route Handlers + Server Actions untuk form mutasi internal. REST JSON konsisten.

### 20.1 Konvensi

- Prefix `/api/v1`
- Auth: session cookie httpOnly
- Error: `{ error: { code, message, details? } }`
- Validasi Zod di boundary
- Pagination: `?cursor=&limit=`
- RBAC middleware per route
- Tidak expose field internal (`passwordHash`)

### 20.2 Endpoint MVP

**Auth**  
`POST /api/v1/auth/register` (jika diaktifkan)  
`POST /api/v1/auth/login`  
`POST /api/v1/auth/logout`  
`GET  /api/v1/me`

**Student**  
`GET  /api/v1/student/home`  
`GET  /api/v1/topics`  
`GET  /api/v1/topics/:slug`  
`GET  /api/v1/lessons/:id`  
`POST /api/v1/lessons/:id/progress`  
`GET  /api/v1/simulations/:slug`  
`POST /api/v1/simulations/:slug/compute`  ← body state, server atau client-engine; **compute murni boleh client**, persist event ke server  
`GET  /api/v1/molecules/:id`  
`GET  /api/v1/quizzes/:id`  
`POST /api/v1/quizzes/:id/attempts`  
`POST /api/v1/quizzes/attempts/:id/answers`  
`POST /api/v1/quizzes/attempts/:id/complete`  
`GET  /api/v1/challenges/:slug`  
`POST /api/v1/challenges/:slug/attempts`  
`POST /api/v1/challenges/attempts/:id/submit`  
`GET  /api/v1/profile`  
`POST /api/v1/classrooms/join`  
`GET  /api/v1/notifications`  
`POST /api/v1/ai/tutor`  
`POST /api/v1/analytics/events`

**Teacher**  
`GET  /api/v1/teacher/dashboard`  
`CRUD /api/v1/teacher/classrooms`  
`POST /api/v1/teacher/classrooms/:id/join-code`  
`GET  /api/v1/teacher/classrooms/:id/students`  
`GET  /api/v1/teacher/students/:id`  
`CRUD /api/v1/teacher/assignments`  
`GET  /api/v1/teacher/reports/class/:id`  
`GET  /api/v1/teacher/reports/topics-attention`  
`POST /api/v1/teacher/ai/lesson-plan` (P1)

**Admin**  
CRUD resources di `/api/v1/admin/*` sesuai modul  
`GET  /api/v1/admin/reports/overview`  
`PUT  /api/v1/admin/ai-settings`  
`PUT  /api/v1/admin/settings`

### 20.3 Di mana chemistry dihitung?

- **Client:** frame-by-frame sim (pH slider) memakai bundle `chemistry` yang sama, agar 60fps tanpa roundtrip
- **Server:** recompute pada submit challenge / graded experiment untuk anti-cheat
- Satu source: `src/lib/chemistry` di-import kedua sisi (hindari drift)

---

## 21. Authentication & Authorization

### Auth.js v5

- Provider: Credentials (email + password) MVP
- Session: JWT atau database session (database session lebih mudah revoke — **pilih database session**)
- Password: Argon2id atau bcrypt cost ≥ 12
- Cookie: `Secure`, `HttpOnly`, `SameSite=Lax`

### RBAC

```
src/lib/auth/rbac.ts
can(user, permission, resource?)
```

Proteksi:

- `middleware.ts` untuk prefix `/(student|teacher|admin)`
- Server-side check di setiap mutation
- Guru hanya akses classroom miliknya
- Siswa hanya akses assignment/kelasnya

### Keamanan auth tambahan

- Rate limit login (Redis atau unstorage memory di single instance, Redis di prod)
- Lockout progresif
- CSRF: same-site cookie + origin check untuk mutasi
- Tidak ada role di client sebagai sumber kebenaran

---

## 22. Notification Architecture

### Channel

| Channel | MVP | Catatan |
| --- | --- | --- |
| In-app inbox | P1 (hook data model P0) | Bell di header |
| Web Push | P2 | VAPID + service worker |
| Email | P2 | Outbox pattern + provider (Resend/SES) |

### Event contoh

- Daily Challenge tersedia
- Tugas baru dari guru
- Streak hampir putus
- Kuis dinilai
- Badge baru

### Pipeline

`domain event → notification_service.create → persist notifications → (P2) push/email dispatcher`

Jangan kirim notifikasi langsung dari UI.

---

## 23. Analytics

### Event wajib

```
lesson_started
lesson_completed
simulation_started
simulation_variable_changed
simulation_completed
quiz_started
quiz_completed
challenge_started
challenge_completed
ai_tutor_used
teacher_assignment_created
classroom_joined
xp_awarded
badge_earned
```

### Implementasi

- Client beacon `POST /api/v1/analytics/events` (batch)
- Server juga write saat mutation penting (quiz complete) agar tidak hilang jika client gagal
- Jangan pakai analytics sebagai source of truth progress — progress punya tabel sendiri
- Teacher/admin report mengagregasi `topic_mastery`, attempts, dan events

### Privacy

- Tidak log isi chat AI mentah ke analytics publik
- Retention policy di settings (default 12 bulan events)

---

## 24. PWA

### MVP (Phase 10, sebelum rilis demo)

- `manifest.webmanifest`: nama CHEMPLAY, theme dark blue, icons 192/512
- `display: standalone`
- Service worker: **Serwist** atau `next-pwa` — pilih Serwist (maintenance lebih baik)
- Offline shell: logo + "Kamu sedang offline" + lesson text yang sudah di-cache
- Precache app shell; runtime cache GET lesson JSON (stale-while-revalidate)
- Jangan cache API mutasi
- Update toast: "Versi baru CHEMPLAY tersedia"

### Bukan MVP

- Offline simulasi 3D lengkap
- Offline AI
- Background sync kompleks

---

## 25. Design System

### Karakter

Modern, clean, educational, science-inspired, rounded, **fun tanpa childish**.

### Warna

| Token | Hex | Pakai |
| --- | --- | --- |
| `--navy` | `#0D47A1` | student bg / primary dark |
| `--teal` | `#00BCD4` | aksen interaktif |
| `--purple` | `#7B1FA2` | sekunder, AI |
| `--success` | `#00E676` | benar, XP |
| `--warning` | `#FFB300` | reward, streak |
| `--surface` | `#FFFFFF` | text card / teacher bg |
| `--ink` | `#0A1628` | teks di light |

Student: dark navy + gradient teal/purple, **area konten kontras tinggi** (card terang atau teks putih di glass card dengan overlay).  
Teacher/Admin: light gray canvas, navy primary button.

### Tipografi

- Sans UI: `Plus Jakarta Sans` atau `Inter`
- Rumus: KaTeX
- Jangan pakai italic panjang di mobile

### Komponen wajib

Button (primary/secondary/text), Card, Badge, Progress, Modal, Drawer, Tabs, Tooltip, Toast, Skeleton, EmptyState, ErrorState, MoleculeCard, ExperimentCard, LessonCard, PHMeter, StreakChip, XPToast, BottomNav, Sidebar.

### Motion

Framer Motion singkat (150–250ms). Hormati `prefers-reduced-motion`.

### Mobile UX

- Min touch 44×44
- Tidak ada overflow-x
- Slider simulasi ibu jari-friendly
- Molecule viewer tinggi max 50vh di mobile
- Bottom nav tidak menutup CTA utama (padding-bottom)

---

## 26. Recommended Tech Stack

| Lapisan | Pilihan | Alternatif ditolak (alasan) |
| --- | --- | --- |
| App | Next.js 15 App Router, React 19, TypeScript strict | Remix — ekosistem PWA/contoh lebih sedikit untuk tim agent |
| UI | Tailwind CSS v4 + shadcn/ui | Chakra — kurang selaras utility-first |
| Animation | Framer Motion | |
| 3D | Three.js + React Three Fiber + Drei | Babylon — lebih berat untuk molekul kecil |
| Chart | Recharts | |
| Equation | KaTeX (`rehype-katex` / komponen `ChemText`) | MathJax lebih berat |
| Auth | Auth.js v5 | Clerk — vendor lock, biaya, kurang kontrol RBAC sekolah |
| ORM | Prisma | Drizzle mungkin lebih ringan, Prisma unggul migrasi/agent DX |
| DB | PostgreSQL 16 | Mongo — relasi kurikulum lemah |
| Cache / limit | Redis (prod), memory (dev) | |
| Realtime | SSE MVP, Socket.IO P1 | Supabase Realtime — hanya jika pindah whole BaaS |
| Storage | S3 compatible (Cloudflare R2 / MinIO dev) | |
| AI | Abstraction; OpenAI + Gemini | Hardcode satu vendor |
| PWA | Serwist | |
| Test | Vitest + Testing Library + Playwright | |
| Lint | ESLint + Prettier + Husky opsional | |
| Deploy | Docker + Vercel atau VPS Node | Vercel bagus PWA/SSR; DB tetap managed Postgres |

**Mengapa bukan NestJS di MVP:** domain masih satu produk, AI agent lebih andal di satu Next.js tree, latency BFF rendah. Ekstrak `src/server/services` tetap berlapis agar migrasi Nest nanti tidak menyakitkan.

**Mengapa bukan Unity/WebGL lab:** biaya konten tinggi, sulit CMS, berat di HP. Canvas/SVG + R3F lebih maintainable.

---

## 27. Folder Structure

```
webservers_chemplay/
  plan.md
  README.md
  package.json
  prisma/
    schema.prisma
    migrations/
    seed.ts
    seed/
      schools.ts
      users.ts
      curriculum-asam-basa.ts
      quizzes.ts
      simulations.ts
  public/
    icons/
    manifest.webmanifest
    molecules/
  src/
    app/
      (marketing)/
      (auth)/login/
      (student)/
        beranda/
        eksperimen/
        materi/
        kuis/
        profil/
        lab/
        ai-tutor/
      (teacher)/
      (admin)/
      api/v1/
      offline/
      layout.tsx
    components/
      ui/                 # shadcn
      chem/               # ChemText, Equation, PHMeter
      layout/             # BottomNav, Sidebar, AppHeader
    features/
      home/
      lessons/
      simulations/
      lab/
      quiz/
      challenge/
      gamification/
      classroom/
      teacher-dashboard/
      admin-cms/
      ai-tutor/
      periodic-table/     # P1
      atom-builder/       # P1
      real-life/          # P1
    lib/
      chemistry/          # PURE scientific core
      simulations/        # runtime schema engine
      ai/
      auth/
      analytics/
      notifications/
      db.ts
      validators/
    server/
      services/           # lessonService, quizService, ...
      policies/
    types/
    hooks/
    styles/
      globals.css
    test/
      chemistry/
      e2e/
  .env.example
```

### Fungsi direktori penting

| Path | Fungsi |
| --- | --- |
| `src/lib/chemistry` | Perhitungan & aturan reaksi; boleh diimpor client & server; **dilarang import React** |
| `src/lib/simulations` | Load definition, tick, mapping control → engine |
| `src/features/*` | UI + hooks satu domain; tidak lintas-import dalam |
| `src/server/services` | Orkestrasi DB, XP, mastery, RBAC |
| `src/app/api/v1` | HTTP boundary tipis: parse → service → json |
| `prisma/seed` | Demo SMA Demo CHEMPLAY |

---

## 28. Environment Variables

```bash
# App
NODE_ENV=development
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXT_PUBLIC_APP_NAME=CHEMPLAY

# DB
DATABASE_URL=postgresql://chemplay:chemplay@localhost:5432/chemplay

# Auth
AUTH_SECRET=          # wajib, random 32+
AUTH_URL=http://localhost:3000

# Redis (opsional dev)
REDIS_URL=

# Storage
S3_ENDPOINT=
S3_BUCKET=
S3_ACCESS_KEY=
S3_SECRET_KEY=
S3_REGION=auto

# AI — jangan prefix NEXT_PUBLIC
AI_PROVIDER=openai
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4.1-mini
GEMINI_API_KEY=
GEMINI_MODEL=gemini-2.0-flash
ANTHROPIC_API_KEY=
ANTHROPIC_MODEL=claude-sonnet-4-5
AI_DAILY_TOKEN_LIMIT_STUDENT=50000
AI_DAILY_TOKEN_LIMIT_TEACHER=200000

# Push (P2)
VAPID_PUBLIC_KEY=
VAPID_PRIVATE_KEY=

# Email (P2)
EMAIL_FROM=CHEMPLAY <noreply@example.com>
RESEND_API_KEY=

# Feature flags default
FEATURE_AI_TUTOR=true
FEATURE_LIVE_CLASS=false
FEATURE_FREE_LAB=false
```

`.env` tidak di-commit. `.env.example` tanpa secret nyata.

---

## 29. Development Phases

Urutan dioptimalkan terhadap **dependency**, bukan jumlah fitur.

```
Phase 0  Foundation
   ↓
Phase 1  Auth + User + School + RBAC
   ↓
Phase 2  Curriculum schema + CMS data + Seed Asam Basa
   ↓
Phase 3  Chemistry Engine + scientific tests
   ↓
Phase 4  Student shell + Home + Lesson player
   ↓
Phase 5  Simulation Engine + Acid-Base + Titration
   ↓
Phase 6  MolecularViewer
   ↓
Phase 7  Quiz + Progress + Gamification
   ↓
Phase 8  Teacher Classroom + Dashboard
   ↓
Phase 9  AI Tutor basic
   ↓
Phase 10 Admin CMS
   ↓
Phase 11 PWA + Performance + A11y + Demo hardening
```

**Phase 12+ (bukan MVP):** Virtual Lab full, Sandbox, Periodic Table, Atom Builder, Chemistry Around Us, Gas/Rate/Eq/Electrochem, Live Classroom, AI Teaching Assistant penuh, Push/Email.

Alasan Chemistry Engine (3) sebelum Lesson UI (4): lesson Asam Basa bergantung pada output engine; menunda engine menghasilkan UI palsu.

Admin CMS (10) setelah seed: seed mengunci format JSON block; CMS mengikuti schema yang sudah dipakai player.

AI (9) setelah progress/quiz: context tutor membutuhkan mastery & misses.

---

## 30. Detailed Task Breakdown

Cara pakai: AI agent mengerjakan **satu phase sampai checklist dan tes phase itu lulus**, baru lanjut. Jangan parallel sembarangan kecuali dinyatakan independen.

---

### Phase 0 — Foundation & Architecture

**Depends on:** nothing  
**Unlocks:** semua

#### Repo & tooling

- [ ] Inisialisasi Next.js TS di `webservers_chemplay/`
- [ ] Aktifkan `strict` TypeScript, `noUncheckedIndexedAccess`
- [ ] Tailwind + shadcn/ui + token warna CHEMPLAY
- [ ] ESLint, Prettier, path alias `@/`
- [ ] Struktur folder sesuai §27
- [ ] `.env.example` sesuai §28
- [ ] Docker Compose: Postgres 16 + Redis + MinIO
- [ ] README: cara `pnpm install`, `docker compose up`, `prisma migrate`, `pnpm dev`
- [ ] Health route `GET /api/health`

#### Design tokens & primitive UI

- [ ] CSS variables navy/teal/purple/success/warning
- [ ] Button, Card, Badge, Progress, Input, Tabs, Skeleton, EmptyState, ErrorState
- [ ] Toast provider
- [ ] Typography + KaTeX stylesheet

**Exit criteria:** `pnpm dev` jalan, halaman kosong bertoken, Postgres up.

---

### Phase 1 — Authentication + User + School

**Depends on:** Phase 0  
**Unlocks:** semua fitur user

- [ ] Prisma models: users, profiles, schools, school_memberships
- [ ] Migration
- [ ] Auth.js Credentials + Prisma adapter
- [ ] Register/invite policy (MVP: seed user, form login)
- [ ] Login page mobile-friendly
- [ ] Logout
- [ ] `GET /api/v1/me`
- [ ] Role redirect: student→beranda, teacher→dashboard, admin→overview
- [ ] Middleware proteksi route group
- [ ] `can()` RBAC helper + tes
- [ ] Password hashing
- [ ] Rate limit login
- [ ] Seed users: Raka (student), Bu Anisa (teacher), Admin
- [ ] Unit test auth helpers
- [ ] E2E: login student sukses, teacher tidak bisa buka `/admin`

**Exit criteria:** tiga role login dan ter-redirect benar.

---

### Phase 2 — Curriculum + Seed Asam & Basa

**Depends on:** Phase 1  
**Unlocks:** Lesson player, CMS

- [ ] Models kurikulum → content_blocks, media_assets
- [ ] Models molecules, elements (dataset minimal)
- [ ] Relasi topic–simulation placeholder
- [ ] Zod schema `ContentBlock`
- [ ] Service `getTopicBySlug`, `getLessonById` (published only untuk student)
- [ ] Seed curriculum default + grade XI + subject Kimia
- [ ] Seed topic Asam & Basa + lesson micro-cards sesuai §18
- [ ] Seed topic shell lain `publishedAt=null`
- [ ] API student topics/lessons
- [ ] Tes: student tidak melihat unpublished

**Exit criteria:** API mengembalikan lesson Asam & Basa terstruktur block, bukan HTML hardcoded.

---

### Phase 3 — Chemistry Engine

**Depends on:** Phase 0 (bisa overlap akhir Phase 1, **tidak** bergantung UI)  
**Unlocks:** Simulasi, lab, challenge netralisasi

- [ ] Folder `src/lib/chemistry` tanpa React
- [ ] Units + constants (Kw, R, Faraday opsional)
- [ ] `calculatePH` strong acid/base + air
- [ ] `mixSolutions` strong–strong
- [ ] `titrationPoint` + `titrationCurve`
- [ ] `indicators` warna vs pH
- [ ] `predictReaction` katalog awal: HCl+NaOH, AgNO₃+NaCl, no-reaction pair
- [ ] `formatEquation` (molecular, net ionic)
- [ ] Zod input validation
- [ ] Vitest: pH 0.1 M HCl = 1.00 ± 0.02
- [ ] Vitest: pH 0.1 M NaOH = 13.00 ± 0.02
- [ ] Vitest: ekuivalen titrasi 25 mL 0.1 M → pH ≈ 7
- [ ] Vitest: AgNO₃+NaCl → endapan AgCl
- [ ] Vitest: NaCl+KCl → no observable reaction
- [ ] Tes stoikiometri mol netralisasi

**Exit criteria:** seluruh tes kimia di atas hijau tanpa UI.

---

### Phase 4 — Student Shell + Home + Lesson Player

**Depends on:** Phase 1, Phase 2  
**Unlocks:** pengalaman belajar (simulasi menyusul)

#### App shell

- [ ] Route group `(student)` + bottom nav 5 item
- [ ] Header greeting / title + XP chip + streak (data dummy-safe: 0 jika belum Phase 7)
- [ ] Dark student theme
- [ ] Responsive 375px

#### Home

- [ ] Route `/beranda`
- [ ] Student header `Halo, {name}!`
- [ ] Learning progress card
- [ ] Quick experiment card
- [ ] Category chips dari topic featured
- [ ] Continue learning
- [ ] Daily challenge card (hide jika belum ada)
- [ ] Streak
- [ ] Connect `GET /api/v1/student/home`
- [ ] Loading / empty / error
- [ ] Responsive test
- [ ] Unit test mapper DTO
- [ ] E2E: login → beranda menampilkan nama Raka

#### Lesson player

- [ ] Daftar materi
- [ ] Topic Asam & Basa tabs mode
- [ ] Render block types: text, heading, callout, equation (KaTeX), image, phenomenon
- [ ] Next/prev micro card
- [ ] Persist progress `POST .../progress`
- [ ] Dilarang render rumus sebagai block pertama pada lesson fenomena
- [ ] Empty/error
- [ ] E2E: buka lesson, next 2 card, progress > 0

**Exit criteria:** Raka melihat home dan menelusuri card Asam & Basa dari CMS.

---

### Phase 5 — Simulation Engine + Acid-Base + Titration

**Depends on:** Phase 3, Phase 2, Phase 4 (embed di lesson)  
**Unlocks:** unique value, challenge pH, present mode dasar

#### Engine runtime

- [ ] Tipe `SimulationDefinition`
- [ ] Loader dari `simulation_configs`
- [ ] State store (URL-safe serializable)
- [ ] Registry renderer
- [ ] Event analytics hooks
- [ ] Dynamic import renderer

#### Acid-Base

- [ ] Definition JSON: substance, concentration, volume, indicator
- [ ] Renderer beaker color + pH meter + ion list + equation
- [ ] onChange panggil `mixSolutions` / `calculatePH` tanpa reload
- [ ] Toggle particle / symbolic
- [ ] Seed + admin metadata
- [ ] Embed di lesson
- [ ] Tes integrasi: ubah [NaOH] → pH naik
- [ ] E2E: set 10 mL NaOH 0.1 M, pH update tanpa reload

#### Titration

- [ ] Definition: analyte HCl, titrant NaOH, slider volume
- [ ] Renderer buret + flask + pH + kurva
- [ ] Reset / Mulai / Auto Titrasi
- [ ] Toggle Tampilan Molekul (ion)
- [ ] Auto titrasi berhenti di ekuivalen ±1 drop
- [ ] Tes kurva melewati pH 7 di Ve
- [ ] E2E: geser 12.50 mL, pH tampil, kurva update

#### Present mode

- [ ] Route/query present, UI fullscreen, kontrol besar

**Exit criteria:** dua simulasi ilmiah benar, usable di 375px.

---

### Phase 6 — Molecular Visualization

**Depends on:** Phase 2 (molecule data), Phase 4  
**Unlocks:** animasi lesson, toggle 3D

- [ ] `MolecularViewer` 2D SVG
- [ ] `MolecularViewer` 3D R3F dynamic import
- [ ] Rotate, zoom, label, highlight, bonds
- [ ] Fallback 2D jika no WebGL
- [ ] Seed struktur H₂O, CO₂, CH₄, NH₃, HCl, NaCl
- [ ] Block type `molecule` di lesson player
- [ ] Reduced motion → 2D
- [ ] Bundle check: Three.js tidak masuk `/beranda`
- [ ] Visual tes manual mobile
- [ ] Unit tes parser structureJson

**Exit criteria:** lesson menampilkan H₂O 3D/2D; home bundle tanpa Three.js.

---

### Phase 7 — Quiz + Progress + Gamification

**Depends on:** Phase 1–4; challenge pH depends Phase 5  
**Unlocks:** mastery, teacher analytics, AI context

#### Quiz

- [ ] Models quiz, questions, options, attempts, answers
- [ ] Support `mcq` + `true_false` (MVP)
- [ ] Stem mendukung equation + image + molecule
- [ ] Player: progress, pilih opsi, kunci, penjelasan
- [ ] XP per benar + bonus sempurna
- [ ] Seed 10 soal Asam & Basa
- [ ] Validasi: 1 attempt graded vs practice unlimited
- [ ] Tes scoring
- [ ] E2E: jawab benar → "Benar!" + penjelasan + XP

#### Progress & mastery

- [ ] Update `learning_progress` & `topic_mastery` on complete
- [ ] Home progress & continue memakai data nyata
- [ ] Profil mastery bars
- [ ] Recommended next lesson
- [ ] Tes rumus mastery

#### Gamification

- [ ] `awardXp` idempotent
- [ ] Level table seed
- [ ] Recompute level on XP
- [ ] Badge engine sederhana (criteria JSON)
- [ ] Streak service + timezone Jakarta
- [ ] Daily challenge seed
- [ ] XP toast UI
- [ ] Tes: double submit tidak double XP

#### Challenge MVP: Neutralize The Solution

- [ ] Conditions: target pH 7, resource HCl/NaOH/H₂O
- [ ] Server verify via chemistry engine
- [ ] Attempts, hints, scoring, XP
- [ ] E2E: kombinasi benar → lulus

**Exit criteria:** kuis + XP + mastery berubah; guru nanti bisa baca angka yang sama.

---

### Phase 8 — Teacher Classroom + Dashboard

**Depends on:** Phase 1, 2, 7  
**Unlocks:** demo flow ujung ke ujung

- [ ] Models classrooms, classroom_students, assignments, submissions
- [ ] Teacher layout light + sidebar
- [ ] Buat classroom + generate join code
- [ ] Student join via kode
- [ ] Seed: XI IPA 1, Raka member
- [ ] Assign topic / quiz / challenge
- [ ] Dashboard KPI cards
- [ ] Class progress
- [ ] Topics needing attention
- [ ] Recent activity
- [ ] Student detail
- [ ] Preview/present simulasi
- [ ] RBAC: guru A tidak lihat kelas guru B
- [ ] E2E: Raka selesai kuis → dashboard Bu Anisa score update (refresh)

**Exit criteria:** acceptance demo student→teacher terpenuhi.

---

### Phase 9 — AI Tutor Basic

**Depends on:** Phase 4, 7 (context); Phase 5 opsional untuk sim state  
**Unlocks:** tombol cara lain, hint kuis

- [ ] `AIProvider` interface + OpenAI + Gemini
- [ ] Factory dari env + `ai_settings`
- [ ] Prompt tutor + hint ladder
- [ ] `POST /api/v1/ai/tutor` dengan context
- [ ] Panel siswa + 5 mode "cara lain"
- [ ] Assessment: 3 hint, tidak ada solution
- [ ] Persist conversation + usage tokens
- [ ] Rate limit + daily quota
- [ ] Feature flag
- [ ] UI error jika quota habis
- [ ] Tes: assessmentMode tidak mengandung kunci jawaban di system+user prompt contract
- [ ] Tes factory provider

**Exit criteria:** Raka bertanya di lesson Asam Basa; jawaban memakai konteks topik; kuis hanya hint.

---

### Phase 10 — Admin CMS

**Depends on:** Phase 2 schema, Phase 5–7 content types  
**Unlocks:** operasi tanpa seed ulang

- [ ] Admin layout + nav §10
- [ ] Overview counts
- [ ] CRUD users/schools/teachers/students
- [ ] Curriculum tree
- [ ] Lesson block editor (text, heading, equation, molecule, simulation, quiz, callout)
- [ ] Publish/unpublish
- [ ] Simulation config JSON editor + validasi Zod
- [ ] Question bank
- [ ] Challenge editor
- [ ] Levels/badges
- [ ] AI settings form
- [ ] Feature flags
- [ ] Audit log pada delete/publish
- [ ] E2E: admin ubah judul lesson → siswa melihat judul baru

**Exit criteria:** konten Asam & Basa bisa diubah dari UI admin.

---

### Phase 11 — PWA + Optimization + A11y + Demo Hardening

**Depends on:** Phase 4–10 UI ada  
**Unlocks:** rilis demo

- [ ] Manifest + icons
- [ ] Service worker + offline shell
- [ ] Cache lesson text
- [ ] Update notification
- [ ] Dynamic import sim & 3D
- [ ] Image optimization
- [ ] Pagination admin/teacher lists
- [ ] Keyboard nav + focus ring
- [ ] ARIA pada nav, meter pH, opsi kuis
- [ ] Contrast check student cards
- [ ] Reduced motion
- [ ] Lighthouse mobile perform & a11y baseline
- [ ] Replay E2E demo flow penuh
- [ ] Seed idempotent `pnpm prisma db seed`

**Exit criteria:** installable PWA; demo flow 1 kali jalan tanpa data manual.

---

### Phase 12+ — Post-MVP (checklist ringkas, jangan dikerjakan sebelum MVP diterima)

#### Virtual Lab + Sandbox

- [ ] Equipment palette + drag
- [ ] Chemical shelf
- [ ] Guided experiment runner generik
- [ ] Free mix + `predictReaction`
- [ ] Macro/particle/symbolic result panel
- [ ] Perluas katalog reaksi presipitasi & redoks sederhana

#### Periodic Table

- [ ] Grid 118, filter kategori
- [ ] Detail element
- [ ] Drag Na ke Cl → transfer elektron

#### Atom Builder

- [ ] Kontrol p/n/e
- [ ] Tentukan unsur, isotop, muatan, stabilitas
- [ ] Visual orbit realtime

#### Chemistry Around Us

- [ ] 9 case awal + link konsep
- [ ] Entry dari home

#### More simulations

- [ ] Gas, Rate, Equilibrium, Electrochemistry sebagai plugin definition + renderer + chemistry functions + tes

#### Live Classroom

- [ ] live_sessions + SSE/WebSocket
- [ ] Voting siswa
- [ ] Sync state simulasi guru → siswa

#### AI Teaching Assistant

- [ ] Generate RPP 45 menit editable
- [ ] Insight "N siswa belum paham X"

#### Notifications P1/P2

- [ ] In-app inbox
- [ ] Push + email templates

---

## 31. Testing Strategy

### Piramida

| Jenis | Tool | Fokus |
| --- | --- | --- |
| Unit | Vitest | chemistry, XP idempotency, mastery formula, RBAC, Zod |
| Integration | Vitest + Prisma test DB | attempt→xp→mastery, join classroom |
| Component | Testing Library | Home cards, quiz feedback, lesson next |
| E2E | Playwright | Demo flow, authz, admin edit |
| Visual/responsive | Playwright viewports 375 / 768 / 1280 | overflow, touch targets |
| A11y | axe-core di Playwright | nav, forms, quiz |
| AI contract | Vitest mock provider | assessmentMode, context fields, quota |
| Security | checklist + route tests | horizontal privilege |

### Chemistry tests (wajib, tidak boleh di-skip)

```
calculatePH(0.1 M HCl) ≈ 1.00
calculatePH(0.1 M NaOH) ≈ 13.00
calculatePH(1e-8 M HCl) mempertimbangkan air (bukan 8)
mix equal mol HCl/NaOH → pH ≈ 7
titration Ve = C_a V_a / C_b
indicator color at pH 3 vs 10
predictReaction(AgNO3, NaCl).macro.precipitate === "AgCl"
predictReaction(NaCl, KNO3).type === "no_observable_reaction"
```

### AI tests

- Mock provider, jangan panggil jaringan di CI default
- Snapshot system prompt mengandung larangan jawaban graded
- Usage increment

### CI

GitHub Actions: lint → unit → e2e (service postgres). Chemistry job boleh fail-fast.

---

## 32. Security

- Authn + Authz + RBAC di server
- Validasi Zod semua input
- Prisma parameterized (no raw SQL string concat)
- CSP ketat; izinkan KaTeX/worker 3D seperlunya
- XSS: tidak `dangerouslySetInnerHTML` untuk konten user; konten CMS sanitasi
- CSRF: same-site + origin
- Rate limit: login, AI, analytics flood
- Secrets hanya server env
- Upload: tipe/ukuran/mime allowlist, scan opsional
- Audit log admin
- Privilege: siswa tidak boleh `compute` challenge lalu self-award tanpa server verify
- Quiz graded: kunci `isCorrect` tidak dikirim sebelum submit (atau kirim hanya setelah lock)
- Dependency audit `pnpm audit`

---

## 33. Performance

Target: interaktif < 200ms setelah hydrated di HP mid-range untuk UI biasa; sim 2D ≥ 30fps.

- Dynamic import: R3F, tiap renderer sim, Recharts, AI panel
- Lesson images `next/image`
- Jangan prefetch semua molekul
- Pagination 20 default
- Index DB §19.8
- Cache topic list (`unstable_cache` / tag) invalidate on CMS publish
- Cap pixel ratio 3D
- Analytics batch 5s
- Hindari waterfalls: home DTO satu request

Budget kasar JS initial student home: **< 200KB gzip** tanpa Three.js.

---

## 34. Deployment

### Dev

```
docker compose up -d
pnpm install
pnpm prisma migrate dev
pnpm prisma db seed
pnpm dev
```

### Prod (rekomendasi awal)

- App: Vercel atau container Node di VPS
- DB: managed Postgres (Neon/Supabase/RDS)
- Redis: Upstash / managed
- Storage: R2
- Observability: Sentry + request logs
- Backup Postgres harian
- Migrasi: `prisma migrate deploy` di release
- Zero-downtime: backward-compatible migrations

### Environments

`local` · `staging` (seed demo) · `production`

Staging wajib punya akun Raka / Bu Anisa untuk QA.

---

## 35. MVP Definition

MVP adalah **produk sempit yang utuh**, bukan kerangka kosong.

### In scope

- Auth student / teacher / admin
- Student PWA shell + home
- Kurikulum CMS-backed
- Modul **Asam & Basa** lengkap secara pedagogi (fenomena → sim → rumus)
- MolecularViewer (H₂O minimal, 6 molekul seed)
- Acid-Base simulator
- Titration simulator + guided experiment titrasi
- Kuis MCQ/TF + penjelasan + XP
- Challenge Neutralize The Solution
- Progress, mastery, level, badge dasar, streak, daily challenge
- AI Tutor basic + hint + cara lain
- Classroom join code + assignment
- Teacher dashboard KPI + attention + student detail + present sim
- Admin CMS untuk lesson/quiz/sim/user/school/AI settings
- Seed SMA Demo CHEMPLAY
- Tes kimia otomatis
- PWA installable + offline shell

### Out of scope MVP

- Gas/Rate/Equilibrium/Electrochem penuh
- Free lab lengkap + drag equipment
- Periodic table combination
- Atom builder
- Chemistry Around Us
- Live voting realtime
- Matching/numeric/short answer (boleh menyusul cepat jika waktu sisa)
- Push/email
- Multi sekolah kompleks / SSO
- Adaptive path
- Semua future §37

### Definisi "bukan setengah jadi"

Setiap tombol pada alur demo **bekerja**. Tidak ada "simulasi" yang hanya GIF. Angka pH berasal dari engine. Progress guru = progress siswa.

---

## 36. Acceptance Criteria

Kriteria harus terukur. Ganti yang kabur.

### Auth & role

- Siswa dengan kredensial seed login dan mendarat di `/beranda` menampilkan teks `Halo, Raka!` dalam 3 detik setelah response home.
- Guru login mendarat di dashboard teacher; request ke `/api/v1/admin/users` mengembalikan **403**.
- Admin login mengakses CMS; logout menghapus sesi (request `/api/v1/me` = 401).

### Home

- Home menampilkan level, XP, progress ke level berikutnya dari DB, bukan konstanta UI.
- Continue Learning menampilkan lesson terakhir yang `status != completed` atau lesson berikutnya.
- Pada lebar 375px tidak ada horizontal overflow.

### Lesson pedagogi

- Lesson pengantar Asam & Basa block pertama bertipe `phenomenon` atau visual larutan, **bukan** `equation`.
- Persamaan `HCl + NaOH → NaCl + H₂O` muncul hanya setelah block particle netralisasi.
- Menyelesaikan seluruh card menaikkan `learning_progress.percent` ≥ 80 dan memanggil `lesson_completed`.

### Acid-base simulation

- User memilih 10 mL NaOH 0.1 M dan sistem memperbarui nilai pH di meter **tanpa reload** halaman.
- 25 mL HCl 0.1 M murni menampilkan pH **1.00 ± 0.05**.
- Mengganti indikator mengubah warna beaker sesuai rentang indikator pada pH saat ini.
- Toggle particle menampilkan spesies H⁺, OH⁻, Na⁺, Cl⁻ yang konsisten dengan `mixSolutions`.

### Titration

- Analyte 25.00 mL HCl 0.10 M, titrant NaOH 0.10 M, volume titrant 25.00 mL → pH **7.00 ± 0.15**.
- Auto Titrasi berhenti pada volume ekuivalen ± 0.10 mL.
- Kurva pH memiliki titik di sekitar Ve dengan lonjakan pH.
- Reset mengembalikan volume 0 dan pH awal analyte.

### Molekul

- Viewer H₂O menampilkan 1 O + 2 H; label bisa di-toggle.
- Mode 3D rotate/zoom berfungsi; jika WebGL gagal, mode 2D tampil tanpa crash.
- Network tab pada `/beranda` tidak mengunduh chunk Three.js.

### Quiz & XP

- Menjawab benar opsi asam untuk "Larutan pH 2 bersifat..." menampilkan `Jawaban Benar!`, penjelasan, dan **+XP > 0**.
- Submit ulang attempt yang sama tidak menambah XP (idempotent).
- Setelah kuis, `topic_mastery` Asam Basa berubah dari nilai sebelumnya.

### Challenge

- Dengan resource HCl, NaOH, H₂O, kombinasi yang menghasilkan pH 7.00 ± 0.2 menandai challenge `passed` dan menambah XP.
- Kombinasi pH di luar toleransi mengurangi attempt dan tidak lulus.
- Pada challenge graded, AI Tutor menolak memberikan volume/konsentrasi jawaban.

### Teacher

- Setelah Raka menyelesaikan kuis assigned, dashboard Bu Anisa (refresh) menampilkan aktivitas tersebut dan completion kelas meningkat.
- Join code kelas XI IPA 1 membuat `classroom_students` untuk siswa baru.
- Topics needing attention memuat topic dengan mastery rata-rata < 70% jika data seed/tes memenuhi syarat.

### Admin

- Mengubah judul lesson di CMS dan publish membuat `GET` student mengembalikan judul baru tanpa redeploy.
- Menonaktifkan `FEATURE_AI_TUTOR` membuat `POST /api/v1/ai/tutor` = 403/disabled.

### AI

- Request tutor dari lesson Asam Basa menyimpan `topicId` di `ai_conversations.context`.
- Melebihi `AI_DAILY_TOKEN_LIMIT_STUDENT` mengembalikan error kuota, tidak memanggil provider.

### PWA

- Manifest valid; browser menawarkan install.
- Mode airplane setelah kunjungan: `/offline` atau shell tampil, bukan halaman putih tak tertangani.

### Scientific CI

- Job `pnpm test:chemistry` lulus di CI sebagai required check.

---

## 37. Future Roadmap

Jangan dicampur ke sprint MVP.

1. Multiplayer classroom experiment
2. AR molecule visualization
3. Camera object recognition
4. Voice AI Tutor
5. Collaborative lab
6. Simulation marketplace
7. Teacher-created simulations (builder visual)
8. National competition
9. Leaderboard antar sekolah
10. Chemistry olympiad mode
11. Adaptive learning
12. Personalized curriculum
13. Matching/numeric quiz types (jika belum masuk sisa MVP)
14. Weak acid / buffer engine
15. Hidrolisis & larutan penyangga module
16. Push notification + email
17. SSO Google Workspace for Education
18. Offline sim cache
19. NestJS extraction jika API team memisah
20. Live Classroom WebSocket sync

---

## 38. Technical Risks

| Risiko | Dampak | Mitigasi |
| --- | --- | --- |
| Rumus di UI, tes mustahil | Ilmiah salah, utang besar | Chemistry package murni + CI wajib |
| Scope simulasi meledak | MVP tidak utuh | Hanya 2 sim + 1 challenge |
| Free lab reaksi tak terbatas | Konten salah | Katalog + fallback jujur; Free = P1 |
| Three.js berat di HP | Lag, absen | Dynamic import, 2D fallback, atom cap |
| Biaya AI | Rampung kuota | Abstraction, limit, model kecil, flag |
| Schema-driven engine over-abstract | Lumpuh di awal | Runtime tipis; renderer konkret dulu |
| Realtime premature | Kompleksitas | Present mode lokal dulu |
| Konten kurikulum raksasa | Tidak selesai | Hanya Asam & Basa yang dalam |
| Privilege leak classroom | Data siswa bocor | Tes RBAC E2E |
| Drift client/server chemistry | Cheat / angka beda | Satu modul, server verify graded |

---

## 39. Feature Dependency Map

```
Foundation
  └─ Auth/RBAC/Users/Schools
       ├─ Curriculum/CMS data
       │    ├─ Lesson Player
       │    ├─ Admin CMS (setelah schema stabil)
       │    └─ Molecule records → MolecularViewer
       ├─ Chemistry Engine
       │    ├─ Sim Runtime → Acid-Base → Titration
       │    ├─ Challenge Neutralize
       │    └─ (P1) Lab / Sandbox / more sims
       ├─ Lesson Player + Sim + Molecule
       │    └─ Quiz → XP → Mastery → Home numbers
       │         ├─ Teacher Dashboard / Assignments
       │         └─ AI Tutor context
       └─ Classroom
            └─ Teacher + Live (P1)
```

**Jangan kerjakan** Quiz Attempt sebelum Quiz, Question, User, Progress, Gamification service ada.  
**Jangan kerjakan** AI Tutor sebelum lesson + progress DTO.  
**Jangan kerjakan** Teacher attention topics sebelum `topic_mastery`.  
**Jangan kerjakan** Free Lab sebelum `predictReaction` + katalog.

---

## 40. Sample Data (Seed)

Wajib idempotent.

| Entitas | Nilai |
| --- | --- |
| School | SMA Demo CHEMPLAY |
| Teacher | Bu Anisa — `anisa@chemplay.demo` |
| Student | Raka Pratama — `raka@chemplay.demo` — XI IPA |
| Admin | `admin@chemplay.demo` |
| Classroom | XI IPA 1 — join code `CHEM11` |
| Topic | Asam & Basa (published, featured) |
| Lessons | Fenomena & Ion; pH; Netralisasi; Titrasi |
| Simulations | `acid-base`, `titration` |
| Experiment | Titrasi Asam-Basa guided |
| Quiz | 10 soal Asam & Basa |
| Challenge | Neutralize The Solution |
| Molecules | H₂O, CO₂, CH₄, NH₃, HCl, NaCl |
| Chemicals | HCl, NaOH, NaCl, H₂O, AgNO₃, CuSO₄, Fe, Zn |
| Daily challenge | 10 soal cepat |
| Password dev | tercantum di README **hanya** untuk akun demo lokal |

Setelah seed, demo flow dapat dijalankan tanpa CMS manual.

---

## 41. Demo Flow (Acceptance Utama)

```
Student login (Raka)
  → Home
  → Pilih Asam & Basa
  → Pelajari konsep (fenomena → ion → rumus)
  → Lihat animasi molekul H₂O
  → Jalankan pH simulation
  → Jalankan titration experiment
  → Kerjakan quiz
  → Dapat XP
  → Progress berubah di Home & Profil
  → Teacher dashboard (Bu Anisa) menerima progress
```

Ini adalah **acceptance criteria utama produk**. Setiap phase yang relevan harus menjaga flow ini tidak rusak (regresi E2E `demo-asam-basa.spec.ts`).

---

## 42. Important Development Rules

Saat plan dieksekusi:

1. Kerjakan berdasarkan phase.
2. Jangan membuat seluruh aplikasi sekaligus.
3. Jangan membuat fake functionality.
4. Hindari placeholder yang tidak diperlukan.
5. Semua button utama harus bekerja.
6. Semua form harus divalidasi.
7. Semua API memiliki error handling.
8. Gunakan reusable component.
9. Gunakan strict TypeScript.
10. Hindari `any` kecuali benar-benar diperlukan.
11. Jangan hardcode curriculum ke UI.
12. Jangan hardcode API key.
13. Gunakan environment variable.
14. Gunakan database migration.
15. Seed demo data.
16. Jaga architecture agar simulation dapat bertambah.
17. Pastikan chemistry logic dapat di-test.
18. Pastikan responsive.
19. Pastikan student UX sederhana.
20. Pastikan desain konsisten.
21. Jangan letakkan rumus kimia di komponen presentasional.
22. Jangan load Three.js di halaman yang tidak butuh.
23. Jangan kerjakan fitur yang dependency-nya belum selesai.
24. Setiap PR/phase harus menyertakan tes yang relevan, bukan hanya UI.
25. Setiap state loading, empty, dan error harus ada pada layar siswa/guru/admin yang di-scope.
26. Tombol AI pada kuis/challenge graded hanya boleh memanggil hint ladder.
27. Present Mode guru tidak boleh mengubah data siswa secara diam-diam.
28. Perubahan CMS wajib lewat publish; draft tidak terlihat siswa.
29. Semua rumus kimia dirender KaTeX / `ChemText`, bukan unicode asal-asalan jika bisa dihindari.
30. Tulis commit message yang menjelaskan phase dan tes yang ditambahkan.

---

## 43. How an AI Coding Agent Should Execute This Plan

1. Baca ulang §29 (phases), §30 (checklist), §35 (MVP), §36 (acceptance), §39 (dependency).
2. Mulai **hanya Phase 0**. Jangan scaffold seluruh fitur.
3. Setelah exit criteria phase terpenuhi, commit, lalu Phase berikutnya.
4. Chemistry tests adalah gerbang: jika Phase 3 merah, **dilarang** lanjut ke simulasi palsu.
5. Setelah Phase 8, jalankan E2E demo flow setiap phase berikutnya.
6. Jangan mengisi kurikulum X–XII secara penuh. Cukup struktur + Asam & Basa dalam.
7. Jika diminta "buat semua simulasi", kerjakan plugin P1 **setelah** MVP diterima.
8. Jika stack di dokumen ini bentrok dengan keputusan baru yang tertulis di repo (package.json sudah ada), **ikuti repo** dan update plan — jangan ganti teknologi diam-diam.

### Definition of Done per phase

- Checklist phase tercentang secara nyata (kode + tes, bukan komentar)
- `pnpm lint` dan tes phase lulus
- Tidak ada `TODO` pada jalur demo
- README dev masih akurat

### Definition of Done MVP

- Seluruh acceptance §36 yang berlabel alur demo terpenuhi
- `pnpm test:chemistry` required di CI
- Seed menghasilkan akun Raka, Bu Anisa, Admin
- PWA terpasang di Chrome Android/desktop
- Tidak ada tombol mati di bottom nav dan dashboard guru

---

## 44. Success Metric Produk

Keberhasilan CHEMPLAY **bukan** diukur dari banyaknya menu.

Diukur dari apakah siswa mengalami perpindahan:

**"Kimia sulit dan penuh rumus."**  
menjadi  
**"Oh, ternyata begitu cara kerjanya."**

Keunggulan yang harus terasa dalam 10 menit pertama pemakaian:

**Animation + Simulation + Molecular View + Virtual Experiment + AI Tutor**

bukan dari panjangnya materi bacaan.

Jika siswa bisa menyelesaikan titrasi, melihat H⁺ + OH⁻ → H₂O, lalu baru membaca persamaan, dan guru melihat mastery-nya naik — arsitektur ini sudah benar.

---

*Dokumen ini adalah sumber kebenaran implementasi tahap perencanaan. Source code aplikasi belum dibuat dengan sengaja. Implementasi dimulai dari Phase 0 di folder `webservers_chemplay/`.*
