# Operating Systems Final Exam Prep

A comprehensive, interactive study platform for Operating Systems final exam preparation. Built with Next.js 16, React 19, Three.js, and Tailwind CSS.

## Features

### Study Notes

- **7 Core Units** covering essential Operating Systems concepts
- Expandable accordion sections for focused learning
- Color-coded units for visual organization
- Exam-ready condensed summaries

### ✅ True/False Quiz

- **35 Questions** covering all 7 units
- Instant feedback with detailed explanations
- Progress tracking per unit
- Randomized question order

### 📝 Multiple Choice Quiz

- **40 Questions** with 4 options each
- Unit-specific practice modes
- Detailed explanations for correct/incorrect answers
- Score tracking and statistics

### ✍️ Short Answer Quiz

- **33 Questions** requiring written responses
- Sample answers for self-assessment
- Covers conceptual and applied topics
- Unit-based organization

### 🎯 Mock Exam

- **Timed exam simulation** (90 minutes)
- Mixed question types (TF, MC, SA)
- Real-time progress tracking
- Final score breakdown by category
- Review mode with explanations

### 🎨 UI/UX Features

- **Dark/Light mode** with system preference detection
- **Responsive design** - works on desktop, tablet, mobile
- **3D animated background** using React Three Fiber
- **Collapsible sidebar** for distraction-free studying
- **Smooth animations** and transitions
- **Accessible** - keyboard navigation, ARIA labels

## Tech Stack

| Category        | Technologies                                  |
| --------------- | --------------------------------------------- |
| Framework       | Next.js 16 (App Router), React 19             |
| Styling         | Tailwind CSS 4, CSS Variables                 |
| 3D Graphics     | Three.js, React Three Fiber, React Three Drei |
| UI Components   | shadcn/ui, Radix UI, Lucide React             |
| Type Safety     | TypeScript 5.7                                |
| Package Manager | pnpm                                          |
| Analytics       | Vercel Analytics                              |

## Project Structure

```
operating-system-exam-prep/
├── app/
│   ├── globals.css          # Global styles, CSS variables, theme config
│   ├── layout.tsx           # Root layout with providers
│   └── page.tsx             # Main page with tab navigation
├── components/
│   ├── background-3d.tsx    # Three.js animated background
│   ├── mock-exam.tsx        # Timed mock exam component
│   ├── multiple-choice-quiz.tsx
│   ├── notes-section.tsx    # Study notes with accordions
│   ├── short-answer-quiz.tsx
│   ├── true-false-quiz.tsx
│   ├── theme-provider.tsx   # Theme context provider
│   ├── theme-toggle.tsx     # Dark/light mode switch
│   └── ui/                  # shadcn/ui components
├── lib/
│   ├── os-notes.ts          # Study notes data (7 units, sections, points)
│   ├── os-questions.ts      # All quiz questions (108 total)
│   └── utils.ts             # Utility functions
├── public/                  # Static assets
├── components.json          # shadcn/ui configuration
├── next.config.mjs          # Next.js configuration
├── package.json
├── pnpm-lock.yaml
├── postcss.config.mjs
└── tsconfig.json
```

## Getting Started

### Prerequisites

- Node.js 20+
- pnpm 9+ (recommended) or npm/yarn

### Installation

```bash
# Clone the repository
git clone <your-repo-url>
cd operating-system-exam-prep

# Install dependencies
pnpm install

# Start development server
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build for Production

```bash
# Build the application
pnpm build

# Start production server
pnpm start
```

### Linting

```bash
pnpm lint
```

## Study Content Overview

### 7 Units Covered

1. **Introduction to Operating Systems** - OS concepts, types, services, system calls
2. **Process Management** - Processes, threads, scheduling, synchronization
3. **Memory Management** - Virtual memory, paging, segmentation, allocation
4. **File Systems** - File organization, directories, allocation methods, protection
5. **I/O Systems** - Device management, buffering, caching, disk scheduling
6. **Deadlocks** - Prevention, avoidance, detection, recovery
7. **Distributed Systems** - Network OS, RPC, consensus, fault tolerance

### Question Bank Statistics

| Type            | Count   | Coverage     |
| --------------- | ------- | ------------ |
| True/False      | 35      | All 7 units  |
| Multiple Choice | 40      | All 7 units  |
| Short Answer    | 33      | All 7 units  |
| **Total**       | **108** | **Complete** |

## Customization

### Adding Questions

Edit `lib/os-questions.ts` to add/modify questions. Each question type has its own array:

- `trueFalseQuestions`
- `multipleChoiceQuestions`
- `shortAnswerQuestions`

### Modifying Notes

Edit `lib/os-notes.ts` to update study content. Structure:

```typescript
{
  id: "unit-1",
  number: 1,
  title: "Unit Title",
  summary: "Brief description",
  sections: [
    { heading: "Section Name", points: ["Point 1", "Point 2"] }
  ]
}
```

### Theming

CSS variables in `app/globals.css` control the color scheme:

- `--color-accent-notes` through `--color-accent-exam` for unit colors
- `--color-primary`, `--color-background`, etc. for base theme

## Deployment

### Vercel (Recommended)

```bash
# Install Vercel CLI
pnpm i -g vercel

# Deploy
vercel
```

### Docker

```dockerfile
# Dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile
COPY . .
RUN pnpm build
EXPOSE 3000
CMD ["pnpm", "start"]
```

```bash
docker build -t os-exam-prep .
docker run -p 3000:3000 os-exam-prep
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines

- Follow existing code style and patterns
- Add TypeScript types for new features
- Test on mobile and desktop viewports
- Ensure accessibility (keyboard nav, ARIA)
- Update this README for significant changes

## License

MIT License - see [LICENSE](LICENSE) for details.

## Author

**Yishak** - Operating Systems Final Exam Preparation Platform

---

> **Note:** This platform is designed to facilitate exam preparation. Review all course materials in conjunction with official study guides and instructor-provided resources.
