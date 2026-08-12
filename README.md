# CodeSense AI

**CodeSense AI** helps students understand code the way a senior developer would explain it — line by line, in both English and Hinglish. Paste any code snippet, pick a language, and get a beginner-friendly breakdown of what's happening and *why*.

No more staring at unfamiliar syntax wondering what a line actually does — CodeSense AI explains it in plain terms, and helps you get exam-ready with viva questions, complexity analysis, dry runs, and more.

## ✨ Features

- **Line-by-line Explanation** — English + Hinglish explanations for every line, with the "why" behind it and a beginner tip
- **Viva & MCQs** — Auto-generated oral-exam-style questions to test real understanding, not trivia
- **Time & Space Complexity** — Instant Big-O analysis of your code
- **Dry Run** — Step-by-step execution trace with variable state at each step
- **Algorithm View** — Textbook-style numbered steps + pseudocode, with one-click copy
- **Flowchart** — Auto-generated flowcharts rendered from your code
- **Presentation Mode** — Fullscreen, classroom-friendly walkthrough of the explanation, one line per slide
- **PDF Export** — Export any output tab as a branded PDF
- **Login & History** — Sign in to save and revisit past explanations

## 🖥️ Supported Languages

C · C++ · Java · Python · JavaScript · HTML · CSS

## 🛠️ Tech Stack

- **Framework:** TanStack Start (React 19 + TanStack Router)
- **Styling:** Tailwind CSS v4 + shadcn/ui
- **AI:** Gemini, via the Vercel AI SDK
- **Backend / Auth:** Supabase (Postgres + Auth + Row-Level Security)
- **Deployment:** Cloudflare (via Nitro)

## 🚀 Getting Started

### Prerequisites

- Node.js (LTS recommended)
- A [Supabase](https://supabase.com) project
- An AI provider key configured for the Gemini model used by this app

### Setup

```bash
git clone <this-repository-url>
cd codesense-ai
npm install
```

Copy the example environment file and fill in your own values:

```bash
cp .env.example .env
```

Then start the dev server:

```bash
npm run dev
```

### Environment Variables

See [`.env.example`](.env.example) for the full list. At minimum you'll need your Supabase project URL and publishable key.

## 📦 Build

```bash
npm run build
```

## 🤝 Contributing

Issues and pull requests are welcome. If you're proposing a larger feature, please open an issue first to discuss what you'd like to change.

## 📄 License

_Add your chosen license here (e.g. MIT)._

---

Built for students, by a student — because understanding code should feel like having a patient senior dev sitting next to you, not decoding a textbook alone.
