# Canva AI — Prompt to generate the Auto-Derdacha presentation

> Paste the block below into Canva's **Magic Design / AI Presentation** prompt box. It produces a 14–16 slide deck. If Canva caps prompt length, paste sections in order using the "regenerate / continue" option.

---

## PROMPT (copy from here ⬇)

Create a **modern, vibrant 16-slide pitch deck** for a mobile app project called **"Auto-Derdacha"** — a Flutter meeting recorder and AI summarizer for multilingual conversations (Moroccan Darija, French, English).

**Visual identity (apply across all slides):**
- Theme: Material 3, "colorful" but professional, light mode dominant with two dark accent slides.
- Primary brand purple `#7C3AED`, secondary cyan `#06B6D4`, tertiary amber `#F59E0B`, recording red `#EF4444`.
- Category accent colors used in icons/diagrams: Work `#3B82F6` blue, School `#10B981` emerald, Family `#F472B6` pink, Personal `#8B5CF6` violet.
- Typography: **Inter** for body, **bold display** for titles. Use Cairo for any Arabic glyph callouts.
- Style: rounded corners (16–28 px), soft drop shadows, gradient cards, subtle floating motion if Canva supports it. Avoid corporate stock photos — prefer phone mockups, isometric illustrations, and Material 3 component screenshots.
- Every slide has a tiny purple progress bar at the bottom and the title "Auto-Derdacha" in the footer.

**Slide-by-slide outline:**

**Slide 1 — Cover.** Big title "Auto-Derdacha" with subtitle "Record. Transcribe. Summarize. In Darija, French, and English." Phone mockup mid-screen showing a purple-to-pink gradient record button pulsing. Author line: "Built with Flutter + Groq AI".

**Slide 2 — The problem.** Three pain-point cards:
1. Meetings in Morocco mix Darija + French + English — most STT tools fail on code-switching.
2. Manual notes take hours and miss decisions & action items.
3. Existing tools require expensive subscriptions and a backend.

**Slide 3 — The solution.** Big headline "One tap. Full meeting intelligence." Three bullets: (a) Record on your phone, (b) Groq Whisper transcribes in any of the 3 languages automatically, (c) Llama-3.3-70B produces a structured Markdown summary. Show an arrow flow: 🎙️ → 📝 → ✨.

**Slide 4 — Key features.** A 2×3 grid of feature tiles (icon + 2-line description):
- Multilingual recording (AAC m4a, 16 kHz)
- AI summary with fixed sections (Participants, Décisions, Action items, Risques, Résumé global)
- Folders & categories (Work/School/Family/Personal/Custom + custom color + icon)
- Calendar view with scheduled meetings and reminders
- In-app audio replay with 0.75×/1×/1.5×/2× speed
- Translation to FR/EN + Darija Latin (arabizi) transliteration

**Slide 5 — User flow.** Horizontal flow diagram:
`Record → Stop → Processing (Upload • Transcribe • Summarize) → Meeting Detail Page`. Annotate each arrow with the elapsed step.

**Slide 6 — Architecture overview.** Clean block diagram:
- Top: **Flutter Client (single app, no backend)**.
- Mid layers: **Presentation (Riverpod + go_router)** → **Domain (entities + use-cases)** → **Data (Drift DB + Groq APIs + Audio)**.
- Right side: external services `Groq /audio/transcriptions (Whisper-large-v3)` and `Groq /chat/completions (Llama-3.3-70b-versatile)`.
- Bottom: `flutter_local_notifications` for reminders.

**Slide 7 — The pipeline (sequence).** Use a swimlane / sequence diagram with 5 actors: User · RecordPage · MeetingRepository · Groq Cloud · Drift DB. Show: tap Record → stop → multipart upload → transcript → chat completion → markdown summary → DB insert → navigate to detail. Add a red dashed branch for "5xx / timeout → retry banner, audio file preserved".

**Slide 8 — Data model.** Three rounded entity boxes side-by-side with their fields:
- `Folder` (id, name, category, colorHex, iconKey, createdAt)
- `Meeting` (id, folderId, title, audioPath, transcript, summaryMd, durationMs, language, model, createdAt)
- `CalendarEvent` (id, title, folderId, startAt, endAt, reminderAt, meetingId)
Connect them with cardinality labels: `Folder 1—* Meeting`, `CalendarEvent 0..1 — 0..1 Meeting`.

**Slide 9 — Tech stack.** Logo grid: Flutter, Dart, Riverpod, go_router, Drift, Dio, just_audio, table_calendar, flutter_local_notifications, lucide_icons, flutter_animate, Google Fonts (Inter + Cairo), Groq Cloud. Under each logo write its role in one line.

**Slide 10 — Design system.** Show the brand palette swatches (`#7C3AED`, `#06B6D4`, `#F59E0B`, `#EF4444`) and the category colors. Right side: three component mockups — folder card (gradient + icon + meeting count), record button (purple→pink gradient, pulsing ring), calendar day cell with category dots.

**Slide 11 — Screens (gallery).** A 4-up phone mockup grid: Record page, Calendar with day sheet, Folders grid, Meeting detail with audio player bar. Light shadow + slight tilt for depth.

**Slide 12 — Robustness & UX details.** Two-column list:
- Resilience: chunked uploads above 25 MB, silent-audio detection, retry banner reusing the local file, orphan audio cleanup, Dio retry interceptor with `Retry-After`.
- UX: Material 3 light/dark, Android predictive back, PopScope on every dirty page, double-tap-to-exit, MediaQuery.disableAnimations honored, Semantics on icon-only buttons, 48 dp tap targets, WCAG AA contrast.

**Slide 13 — Implementation journey.** Timeline with 14 milestones (Parts 0–14):
0 Bootstrap · 1 Theme/Router/Shell · 2 Audio pipeline · 3 Groq API · 4 Drift DB · 5 Meeting detail · 6 Folders · 7 Calendar · 8 Animations · 9 Back-button · 10 Robustness · 11 Settings & a11y · 12 QA · 13 Translation + Darija Latin · 14 Edit folder + calendar folder filter. Highlight Part 13 and Part 14 in cyan as the most recent additions.

**Slide 14 — Governance system (unique angle).** Show four append-only artifact icons: `progress.md`, `implementation_plan.md`, `student_lab.md`, `UML.md`. Caption: "Every code change is traced to an `[IP-NNNN]` plan, a `[P-NNNN]` progress entry, a `[SL-NNNN]` lesson, and (if structural) a `[UML-NNNN]` diagram. No file is ever edited — only appended." Subtitle: "Built collaboratively with an AI agent following strict §3 work-loop discipline."

**Slide 15 — What's next.** Three roadmap cards:
- Live streaming + partial summaries during the meeting
- Speaker diarization (who said what)
- Cloud sync + multi-device shared folders

**Slide 16 — Thank you / Q&A.** Centered "Merci · Shukran · Thank you" in three scripts, brand purple gradient background, phone mockup silhouette, contact placeholder line.

**Tone:** confident, builder-mindset, slightly playful. Use short punchy headlines (max 6 words). Body text never longer than 2 lines per bullet. Prefer iconography and diagrams over walls of text.

**Output format:** 16:9 landscape, 16 slides, editable text layers, vector icons (no rasterized logos).

## PROMPT (end ⬆)

---

## Tips for Canva

1. After Canva generates the deck, regenerate any slide whose layout feels too text-heavy — Canva responds well to "make slide N more visual, replace bullets with icons".
2. For the architecture and sequence diagrams (slides 6 & 7), if Canva's layout is weak, ask: *"Replace slide 6 with a clean block diagram using rounded boxes and the brand purple/cyan palette."*
3. Swap the auto-picked phone mockups for ones matching your real screenshots: Canva → *Elements → Frames → Phone* → drag your PNG into the frame.
4. To add real screenshots, run the app, capture from Android Studio's emulator, and drop them into the phone frames on slides 1 and 11.
