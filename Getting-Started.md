# Getting Started

This guide will help you get DosKit up and running on your local machine.

## Prerequisites

- **Node.js** 18+ (recommended: 24.4.1 or later)
- **npm** 9+ or yarn 1.22+
- **Git** for version control

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/cameronrye/doskit.git
cd doskit
```

### 2. Install Dependencies

```bash
npm install
```

This will install all required dependencies including:
- React 19.2.0
- TypeScript 5.9.3
- Vite 7.1.14 (Rolldown variant)
- js-dos 8.3.20
- Testing libraries and development tools

### 3. Start the Development Server

```bash
npm run dev
```

The development server will start at `http://localhost:5173`

### 4. Open in Browser

Navigate to `http://localhost:5173` in your web browser. The DOS emulator will automatically load and present an interactive DOS prompt!

## Quick Start

Once the development server is running, you can:

1. **Interact with the DOS prompt** - Type DOS commands directly
2. **Select an application** - Click the menu to choose from available DOS applications
3. **Use deep linking** - Load specific apps via URL: `http://localhost:5173/?app=secondreality`

## Available Scripts

```bash
# Show all available scripts with descriptions
npm run help

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Run linter
npm run lint

# Run tests
npm run test

# Run tests with UI
npm run test:ui

# Run tests once (CI mode)
npm run test:run

# Run tests with coverage
npm run test:coverage
```

## Next Steps

- [Configuration](Configuration) - Learn how to customize DosKit
- [Usage](Usage) - Explore all features and capabilities
- [Contributing](Contributing) - Contribute to the project
- [Architecture](Architecture) - Understand the technical architecture

## Troubleshooting

If you encounter issues during installation:

1. **Check Node.js version**: `node --version` (should be 18+)
2. **Clear npm cache**: `npm cache clean --force`
3. **Delete node_modules**: `rm -rf node_modules package-lock.json && npm install`
4. **Check for errors**: Review the console output for specific error messages

For more help, see the [Troubleshooting](Troubleshooting) page.

---

Made with ❤️ by [Cameron Rye](https://rye.dev/)

