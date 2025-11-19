# DosKit Architecture

## Overview

DosKit is a cross-platform DOS emulator built with React, TypeScript, and js-dos WebAssembly technology. This document describes the architecture, component hierarchy, data flow, and key design decisions.

## Technology Stack

- **Frontend Framework**: React 19.2.0 with TypeScript
- **Build Tool**: Vite (experimental Rolldown variant for improved performance)
- **Emulator Core**: js-dos v8.3.20 (WebAssembly-based DOSBox)
- **PWA**: Service Worker with offline support and caching
- **Testing**: Vitest with React Testing Library

## Project Structure

```
doskit/
├── public/
│   ├── sw.js                    # Service Worker for PWA functionality
│   ├── js-dos.js                # js-dos library (local copy)
│   └── js-dos.css               # js-dos styles
├── src/
│   ├── components/              # React components
│   │   ├── DosPlayer.tsx        # Core emulator component
│   │   ├── DosPlayerWithApps.tsx # Wrapper with app selection
│   │   ├── DemoSelector.tsx     # Application selector UI
│   │   ├── ErrorBoundary.tsx    # Error handling boundary
│   │   ├── OfflineIndicator.tsx # Network status indicator
│   │   └── UpdateNotification.tsx # PWA update notifications
│   ├── dos-apps/                # DOS application configurations
│   │   ├── second-reality.config.ts
│   │   └── impulse-tracker.config.ts
│   ├── config/                  # Configuration files
│   │   ├── jsdos.config.ts      # js-dos options
│   │   └── dosbox.conf.ts       # DOSBox configuration
│   ├── constants/               # Application constants
│   │   └── app.ts               # Centralized constants
│   ├── types/                   # TypeScript type definitions
│   │   └── js-dos.d.ts          # js-dos type declarations
│   ├── utils/                   # Utility functions
│   │   ├── diskLoader.ts        # File loading utilities
│   │   ├── urlRouting.ts        # URL routing and deep linking
│   │   ├── logger.ts            # Centralized logging
│   │   ├── fetchWithRetry.ts    # Network retry logic
│   │   ├── errorMessages.ts     # User-friendly error mapping
│   │   └── serviceWorkerRegistration.ts
│   ├── App.tsx                  # Root application component
│   └── main.tsx                 # Application entry point
├── scripts/                     # Build and utility scripts
└── tests/                       # Test files
```

## Component Hierarchy

```
App (Root)
├── ErrorBoundary
│   └── DosPlayerWithApps
│       ├── DemoSelector (modal)
│       │   └── App selection UI
│       ├── DosPlayer
│       │   └── js-dos emulator instance
│       ├── Loading overlay
│       └── Error overlay
├── OfflineIndicator
└── UpdateNotification
```

## Data Flow

### Application Loading Flow

1. **User selects an application** in DemoSelector
2. **DemoSelector** calls the app's `loader()` function (lazy loaded)
3. **Loader** fetches files using `diskLoader` utilities with retry logic
4. **Files are passed** to DosPlayerWithApps via callback
5. **DosPlayerWithApps** updates state and passes files to DosPlayer
6. **DosPlayer** initializes js-dos with the files and DOSBox config
7. **Emulator starts** and user can interact with the DOS application

### State Management

Currently using React's built-in state management:

- **Local component state** (useState) for UI state
- **Props drilling** for passing data between components
- **Custom events** for URL-based app loading
- **Callbacks** for parent-child communication

Future consideration: Zustand or Context API for global state.

## Key Features

### 1. Progressive Web App (PWA)

**Service Worker** (`public/sw.js`):

- **Caching Strategy**:
  - Network-first for HTML
  - Cache-first for static assets
  - Stale-while-revalidate for API calls
- **Offline Support**: Works completely offline after first visit
- **Update Notifications**: Alerts users when new version is available

### 2. Deep Linking

**URL Routing** (`src/utils/urlRouting.ts`):

- Load specific apps via URL: `?app=secondreality`
- Browser history integration
- Shareable links
- Refresh-safe

### 3. Error Handling

**Multi-layered approach**:

- Global error handler for uncaught errors
- React Error Boundaries for component errors
- User-friendly error messages
- Error tracking integration ready

### 4. Performance Optimizations

- **OffscreenCanvas**: 10-30% FPS improvement
- **Dynamic CPU Core**: 3-5x faster emulation
- **WebGL Rendering**: 2-5x rendering performance
- **Worker Threads**: Non-blocking UI
- **WASM Preloading**: 200-500ms faster startup

See [Performance Optimizations](Performance-Optimizations) for details.

## Design Decisions

### Why React?

- Component-based architecture
- Large ecosystem and community
- Excellent TypeScript support
- Great developer experience

### Why Vite?

- Fast development server with HMR
- Optimized production builds
- Native ES modules support
- Excellent TypeScript integration

### Why js-dos?

- WebAssembly-based for performance
- Active development and support
- Multiple backend options (DOSBox, DOSBox-X)
- Good documentation and examples

## Next Steps

- [State Management](State-Management) - Learn about state management
- [Error Handling](Error-Handling) - Error handling strategy
- [Performance Optimizations](Performance-Optimizations) - Performance details

---

Made with ❤️ by [Cameron Rye](https://rye.dev/)

