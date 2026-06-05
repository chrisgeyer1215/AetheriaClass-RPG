[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178c6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-19-61dafb?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](https://opensource.org/licenses/MIT)

# Classroom RPG: Aetheria

Aetheria is a gamified classroom platform that turns assignments into immersive quests. Students progress through themed realms, earn artifacts, and receive AI-assisted feedback, while teachers manage standards-aligned curricula and track learning outcomes.

The project is built with React, TypeScript, Vite, Tailwind CSS, and Firebase, with support for sandbox demos, themed experiences, and AI-powered evaluation workflows.

## Highlights

- Quest-based learning experience with XP, leveling, and collectible artifacts
- AI-generated feedback and remediation content for student submissions
- Standards-aligned content for CCSS and AP Literature frameworks
- Multi-role support for students, teachers, and parents
- Sandbox mode for demos, training, and product exploration

## Tech Stack

- Frontend: React 19, TypeScript, Vite
- Styling: Tailwind CSS, Radix UI
- Data and Auth: Firebase
- Visualization: Three.js, React Three Fiber, Recharts
- Testing: Vitest, Testing Library
- AI integration: GitHub Spark LLM support

## Quick Start

### Prerequisites

- Node.js 18 or newer
- npm or pnpm
- Git

### Installation

```bash
git clone https://github.com/organvm-iii-ergon/classroom-rpg-aetheria.git
cd classroom-rpg-aetheria
npm install
npm run dev
```

The development server will start at http://localhost:5173.

### Sandbox Demo

To explore the app with preloaded sample content, open:

```text
http://localhost:5173/?sandbox=true
```

## Project Structure

```text
src/
  components/     # UI components and feature modules
  contexts/       # React context providers
  hooks/          # Custom hooks
  lib/            # Domain logic, utilities, and types
  styles/         # Global styling and theme assets

docs/             # Architecture and implementation notes
research/         # Analysis and planning documents
satellites/       # Supporting automation and media tooling
```

## Development Commands

```bash
npm run dev          # start local development server
npm run build        # create production build
npm run lint         # run ESLint
npm run test         # run Vitest suite
npm run test:coverage # run tests with coverage report
```

## Contributing

Contributions are welcome. Please review the contributing guidelines in [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

## Resources

- Live demo: https://classroom-rpg-aetheria.netlify.app
- Documentation: [docs/README.md](docs/README.md)
- Architecture overview: [docs/architecture/overview.md](docs/architecture/overview.md)

