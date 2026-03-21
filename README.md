# 10x Astro Starter

A modern, opinionated starter template for building fast, accessible, and AI-friendly web applications.

## Tech Stack

- [Astro](https://astro.build/) v5.5.5 - Modern web framework for building fast, content-focused websites
- [React](https://react.dev/) v19.0.0 - UI library for building interactive components
- [TypeScript](https://www.typescriptlang.org/) v5 - Type-safe JavaScript
- [Tailwind CSS](https://tailwindcss.com/) v4.0.17 - Utility-first CSS framework

## Prerequisites

- Node.js v22.14.0 (as specified in `.nvmrc`)
- npm (comes with Node.js)

## Environment Setup

This project uses **nvm (Node Version Manager)** to manage the Node.js version, similar to how Python projects use `venv` for virtual environments.

### First-Time Setup

1. **Install nvm** (if not already installed):

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
```

2. **Load nvm in your current terminal**:

```bash
source ~/.bashrc
```

3. **Navigate to the project directory and install the correct Node.js version**:

```bash
cd 10x-project
nvm install
```

This will automatically read the `.nvmrc` file and install Node.js v22.14.0.

4. **Install project dependencies**:

```bash
npm install
```

### Using the Environment in Future Sessions

When you open a new terminal session:

1. **Load nvm** (if not already loaded):

```bash
source ~/.bashrc
```

2. **Navigate to the project and activate the Node.js version**:

```bash
cd 10x-project
nvm use
```

The `nvm use` command will automatically switch to the Node.js version specified in `.nvmrc` (v22.14.0).

**Note:** The `node_modules` folder serves the same purpose as a Python virtual environment - it isolates your project's dependencies. You don't need to manually activate anything beyond ensuring you're using the correct Node.js version with `nvm use`.

## Getting Started

1. Clone the repository:

```bash
git clone https://github.com/przeprogramowani/10x-astro-starter.git
cd 10x-astro-starter
```

2. Install dependencies:

```bash
npm install
```

3. Run the development server:

```bash
npm run dev
```

4. Build for production:

```bash
npm run build
```

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint
- `npm run lint:fix` - Fix ESLint issues

## Project Structure

```md
.
├── src/
│   ├── layouts/    # Astro layouts
│   ├── pages/      # Astro pages
│   │   └── api/    # API endpoints
│   ├── components/ # UI components (Astro & React)
│   └── assets/     # Static assets
├── public/         # Public assets
```

## AI Development Support

This project is configured with AI development tools to enhance the development experience, providing guidelines for:

- Project structure
- Coding practices
- Frontend development
- Styling with Tailwind
- Accessibility best practices
- Astro and React guidelines

### Cursor IDE

The project includes AI rules in `.cursor/rules/` directory that help Cursor IDE understand the project structure and provide better code suggestions.

### GitHub Copilot

AI instructions for GitHub Copilot are available in `.github/copilot-instructions.md`

### Windsurf

The `.windsurfrules` file contains AI configuration for Windsurf.

## Contributing

Please follow the AI guidelines and coding practices defined in the AI configuration files when contributing to this project.

## License

MIT
