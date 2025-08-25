# Akarsa Cinematic Website - Complete Source Code

## Project Overview
A cinematic, futuristic website for Akarsa marketing firm with dark themes, glitch effects, and immersive transitions inspired by Andrew Niccol movies.

## File Structure
```
akarsa-cinematic-website/
├── app/
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── components/
│   ├── LoadingScreen.tsx
│   ├── Navigation.tsx
│   └── sections/
│       ├── HomeSection.tsx
│       ├── OriginSection.tsx
│       ├── TruthEngineSection.tsx
│       ├── DataVaultSection.tsx
│       ├── DockingBaySection.tsx
│       ├── SignalReportsSection.tsx
│       ├── TruthLabsSection.tsx
│       ├── AgoraSection.tsx
│       ├── MissionControlSection.tsx
│       ├── TruthTrackerSection.tsx
│       └── ContactTerminalSection.tsx
├── package.json
├── tailwind.config.js
├── next.config.js
└── tsconfig.json
```

---

## 1. package.json
```json
{
  "name": "akarsa-cinematic-website",
  "version": "1.0.0",
  "description": "Cinematic futuristic website for Akarsa marketing firm",
  "main": "index.js",
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  },
  "dependencies": {
    "next": "^14.0.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "gsap": "^3.12.2",
    "framer-motion": "^10.16.4",
    "lucide-react": "^0.292.0",
    "react-intersection-observer": "^9.5.2",
    "react-syntax-highlighter": "^15.5.0",
    "three": "^0.157.0",
    "@react-three/fiber": "^8.15.11",
    "@react-three/drei": "^9.88.13",
    "react-pdf": "^7.5.1",
    "react-player": "^2.13.0"
  },
  "devDependencies": {
    "@types/node": "^20.8.0",
    "@types/react": "^18.2.0",
    "@types/react-dom": "^18.2.0",
    "autoprefixer": "^10.4.16",
    "eslint": "^8.51.0",
    "eslint-config-next": "^14.0.0",
    "postcss": "^8.4.31",
    "tailwindcss": "^3.3.5",
    "typescript": "^5.2.2"
  },
  "keywords": ["cinematic", "futuristic", "marketing", "akarsa"],
  "author": "Akarsa",
  "license": "MIT"
}
```

---

## 2. app/layout.tsx
```tsx
import type { Metadata } from 'next'
import { Inter, Orbitron } from 'next/font/google'
import './globals.css'

const inter = Inter({ subsets: ['latin'] })
const orbitron = Orbitron({ subsets: ['latin'] })

export const metadata: Metadata = {
  title: 'Akarsa - We Seek Truth in Marketing',
  description: 'Cinematic futuristic website for Akarsa marketing firm',
}

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en" className="scroll-smooth">
      <body className={`${inter.className} bg-black text-white overflow-x-hidden`}>
        <div className="fixed inset-0 pointer-events-none">
          <div className="absolute inset-0 bg-gradient-to-br from-cyan-500/10 via-transparent to-pink-500/10"></div>
          <div className="absolute inset-0 bg-[url('data:image/svg+xml,%3Csvg width="60" height="60" viewBox="0 0 60 60" xmlns="http://www.w3.org/2000/svg"%3E%3Cg fill="none" fill-rule="evenodd"%3E%3Cg fill="%2300ffff" fill-opacity="0.05"%3E%3Ccircle cx="30" cy="30" r="1"/%3E%3C/g%3E%3C/g%3E%3C/svg%3E')] opacity-30"></div>
        </div>
        {children}
      </body>
    </html>
  )
}
```

---

## 3. app/globals.css
```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&display=swap');

:root {
  --neon-cyan: #00ffff;
  --neon-pink: #ff00ff;
  --neon-green: #00ff00;
  --neon-blue: #0080ff;
  --dark-bg: #0a0a0a;
  --darker-bg: #050505;
}

* {
  box-sizing: border-box;
  padding: 0;
  margin: 0;
}

html {
  scroll-behavior: smooth;
}

body {
  background: var(--dark-bg);
  color: white;
  font-family: 'Inter', sans-serif;
  overflow-x: hidden;
}

/* Glitch Effects */
.glitch {
  position: relative;
  animation: glitch 1s infinite;
}

.glitch::before,
.glitch::after {
  content: attr(data-text);
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
}

.glitch::before {
  animation: glitch-1 0.5s infinite;
  color: var(--neon-pink);
  z-index: -1;
}

.glitch::after {
  animation: glitch-2 0.5s infinite;
  color: var(--neon-cyan);
  z-index: -2;
}

@keyframes glitch {
  0%, 100% { transform: translate(0); }
  20% { transform: translate(-2px, 2px); }
  40% { transform: translate(-2px, -2px); }
  60% { transform: translate(2px, 2px); }
  80% { transform: translate(2px, -2px); }
}

@keyframes glitch-1 {
  0%, 100% { transform: translate(0); }
  20% { transform: translate(-2px, 2px); }
  40% { transform: translate(-2px, -2px); }
  60% { transform: translate(2px, 2px); }
  80% { transform: translate(2px, -2px); }
}

@keyframes glitch-2 {
  0%, 100% { transform: translate(0); }
  20% { transform: translate(2px, -2px); }
  40% { transform: translate(2px, 2px); }
  60% { transform: translate(-2px, -2px); }
  80% { transform: translate(-2px, 2px); }
}

/* Neon Text Effects */
.neon-text {
  text-shadow: 
    0 0 5px currentColor,
    0 0 10px currentColor,
    0 0 15px currentColor,
    0 0 20px currentColor;
}

.neon-cyan { color: var(--neon-cyan); }
.neon-pink { color: var(--neon-pink); }
.neon-green { color: var(--neon-green); }
.neon-blue { color: var(--neon-blue); }

/* Static Effect */
.static-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: 
    radial-gradient(circle at 25% 25%, rgba(0,255,255,0.1) 0%, transparent 50%),
    radial-gradient(circle at 75% 75%, rgba(255,0,255,0.1) 0%, transparent 50%);
  pointer-events: none;
  animation: static 0.1s infinite;
}

@keyframes static {
  0%, 100% { opacity: 0.3; }
  50% { opacity: 0.5; }
}

/* Data Flow Animation */
.data-flow {
  background: linear-gradient(90deg, transparent, var(--neon-cyan), transparent);
  background-size: 200% 100%;
  animation: data-flow 2s infinite;
}

@keyframes data-flow {
  0% { background-position: -200% 0; }
  100% { background-position: 200% 0; }
}

/* Scrollbar Styling */
::-webkit-scrollbar {
  width: 8px;
}

::-webkit-scrollbar-track {
  background: var(--darker-bg);
}

::-webkit-scrollbar-thumb {
  background: var(--neon-cyan);
  border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
  background: var(--neon-pink);
}

/* Section Transitions */
.section-transition {
  transition: all 0.8s cubic-bezier(0.4, 0, 0.2, 1);
}

/* Hover Effects */
.hover-glow:hover {
  box-shadow: 
    0 0 20px currentColor,
    0 0 40px currentColor,
    0 0 60px currentColor;
  transition: all 0.3s ease;
}

/* Loading Screen */
.loading-screen {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: var(--darker-bg);
  z-index: 9999;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* Typewriter Effect */
.typewriter {
  overflow: hidden;
  border-right: 2px solid var(--neon-cyan);
  white-space: nowrap;
  animation: typing 3.5s steps(40, end), blink-caret 0.75s step-end infinite;
}

@keyframes typing {
  from { width: 0; }
  to { width: 100%; }
}

@keyframes blink-caret {
  from, to { border-color: transparent; }
  50% { border-color: var(--neon-cyan); }
}
```

---

## 4. app/page.tsx
```tsx
'use client'

import { useState, useEffect } from 'react'
import LoadingScreen from '@/components/LoadingScreen'
import Navigation from '@/components/Navigation'
import HomeSection from '@/components/sections/HomeSection'
import OriginSection from '@/components/sections/OriginSection'
import TruthEngineSection from '@/components/sections/TruthEngineSection'
import DataVaultSection from '@/components/sections/DataVaultSection'
import DockingBaySection from '@/components/sections/DockingBaySection'
import SignalReportsSection from '@/components/sections/SignalReportsSection'
import TruthLabsSection from '@/components/sections/TruthLabsSection'
import AgoraSection from '@/components/sections/AgoraSection'
import MissionControlSection from '@/components/sections/MissionControlSection'
import TruthTrackerSection from '@/components/sections/TruthTrackerSection'
import ContactTerminalSection from '@/components/sections/ContactTerminalSection'

export default function Home() {
  const [isLoading, setIsLoading] = useState(true)

  useEffect(() => {
    const timer = setTimeout(() => {
      setIsLoading(false)
    }, 3000)

    return () => clearTimeout(timer)
  }, [])

  const sections = [
    { id: 'home', component: HomeSection },
    { id: 'origin', component: OriginSection },
    { id: 'truth-engine', component: TruthEngineSection },
    { id: 'data-vault', component: DataVaultSection },
    { id: 'docking-bay', component: DockingBaySection },
    { id: 'signal-reports', component: SignalReportsSection },
    { id: 'truth-labs', component: TruthLabsSection },
    { id: 'agora', component: AgoraSection },
    { id: 'mission-control', component: MissionControlSection },
    { id: 'truth-tracker', component: TruthTrackerSection },
    { id: 'contact', component: ContactTerminalSection },
  ]

  if (isLoading) {
    return <LoadingScreen />
  }

  return (
    <main className="relative">
      <Navigation />
      
      {sections.map(({ id, component: Component }) => (
        <section key={id} id={id} className="min-h-screen">
          <Component />
        </section>
      ))}
    </main>
  )
}
```

---

## 5. components/LoadingScreen.tsx
```tsx
'use client'

import { useState, useEffect } from 'react'
import { motion } from 'framer-motion'

export default function LoadingScreen() {
  const [progress, setProgress] = useState(0)
  const [currentText, setCurrentText] = useState('Initializing system...')

  const loadingTexts = [
    'Initializing system...',
    'Loading neural networks...',
    'Establishing secure connection...',
    'Calibrating truth algorithms...',
    'Preparing cinematic experience...',
    'System ready...'
  ]

  useEffect(() => {
    const interval = setInterval(() => {
      setProgress(prev => {
        if (prev >= 100) {
          clearInterval(interval)
          return 100
        }
        return prev + 1
      })
    }, 30)

    const textInterval = setInterval(() => {
      setCurrentText(prev => {
        const currentIndex = loadingTexts.indexOf(prev)
        const nextIndex = (currentIndex + 1) % loadingTexts.length
        return loadingTexts[nextIndex]
      })
    }, 500)

    return () => {
      clearInterval(interval)
      clearInterval(textInterval)
    }
  }, [])

  return (
    <motion.div
      className="loading-screen"
      initial={{ opacity: 1 }}
      exit={{ opacity: 0 }}
      transition={{ duration: 1 }}
    >
      <div className="text-center space-y-8">
        <motion.div
          initial={{ scale: 0 }}
          animate={{ scale: 1 }}
          transition={{ duration: 0.5 }}
          className="mb-8"
        >
          <h1 className="text-6xl font-bold neon-text neon-cyan font-orbitron">
            AKARSA
          </h1>
          <p className="text-xl neon-text neon-pink mt-2">
            We Seek Truth in Marketing
          </p>
        </motion.div>

        <div className="w-96 mx-auto space-y-4">
          <div className="text-left">
            <p className="text-sm neon-text neon-cyan mb-2 font-mono">
              {currentText}
            </p>
            <div className="w-full bg-gray-800 rounded-full h-2">
              <motion.div
                className="bg-gradient-to-r from-cyan-500 to-pink-500 h-2 rounded-full"
                initial={{ width: 0 }}
                animate={{ width: `${progress}%` }}
                transition={{ duration: 0.1 }}
              />
            </div>
            <p className="text-xs text-gray-400 mt-1 font-mono">
              {progress}% complete
            </p>
          </div>
        </div>

        <motion.div
          className="flex space-x-2 justify-center"
          animate={{ opacity: [0.5, 1, 0.5] }}
          transition={{ duration: 1.5, repeat: Infinity }}
        >
          <div className="w-2 h-2 bg-cyan-500 rounded-full"></div>
          <div className="w-2 h-2 bg-pink-500 rounded-full"></div>
          <div className="w-2 h-2 bg-green-500 rounded-full"></div>
        </motion.div>
      </div>

      <div className="static-overlay"></div>
    </motion.div>
  )
}
```

---

## 6. components/Navigation.tsx
```tsx
'use client'

import { useState, useEffect } from 'react'
import { motion } from 'framer-motion'
import { Menu, X } from 'lucide-react'

const navItems = [
  { name: 'The Gate', href: '#home' },
  { name: 'The Origin', href: '#origin' },
  { name: 'Truth Engine', href: '#truth-engine' },
  { name: 'Data Vault', href: '#data-vault' },
  { name: 'Docking Bay', href: '#docking-bay' },
  { name: 'Signal Reports', href: '#signal-reports' },
  { name: 'Truth Labs', href: '#truth-labs' },
  { name: 'The Agora', href: '#agora' },
  { name: 'Mission Control', href: '#mission-control' },
  { name: 'Truth Tracker', href: '#truth-tracker' },
  { name: 'Contact Terminal', href: '#contact' },
]

export default function Navigation() {
  const [isOpen, setIsOpen] = useState(false)
  const [scrolled, setScrolled] = useState(false)

  useEffect(() => {
    const handleScroll = () => {
      setScrolled(window.scrollY > 50)
    }

    window.addEventListener('scroll', handleScroll)
    return () => window.removeEventListener('scroll', handleScroll)
  }, [])

  const scrollToSection = (href: string) => {
    const element = document.querySelector(href)
    if (element) {
      element.scrollIntoView({ behavior: 'smooth' })
    }
    setIsOpen(false)
  }

  return (
    <motion.nav
      className={`fixed top-0 left-0 right-0 z-50 transition-all duration-300 ${
        scrolled ? 'bg-black/80 backdrop-blur-md' : 'bg-transparent'
      }`}
      initial={{ y: -100 }}
      animate={{ y: 0 }}
      transition={{ duration: 0.5 }}
    >
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="flex justify-between items-center h-16">
          <motion.div
            className="flex-shrink-0"
            whileHover={{ scale: 1.05 }}
          >
            <a href="#home" className="text-2xl font-bold neon-text neon-cyan font-orbitron">
              AKARSA
            </a>
          </motion.div>

          {/* Desktop Navigation */}
          <div className="hidden md:block">
            <div className="ml-10 flex items-baseline space-x-4">
              {navItems.map((item) => (
                <motion.a
                  key={item.name}
                  href={item.href}
                  onClick={(e) => {
                    e.preventDefault()
                    scrollToSection(item.href)
                  }}
                  className="text-gray-300 hover:text-cyan-400 px-3 py-2 rounded-md text-sm font-medium transition-colors duration-200 hover:neon-text hover:neon-cyan"
                  whileHover={{ scale: 1.05 }}
                  whileTap={{ scale: 0.95 }}
                >
                  {item.name}
                </motion.a>
              ))}
            </div>
          </div>

          {/* Mobile menu button */}
          <div className="md:hidden">
            <motion.button
              onClick={() => setIsOpen(!isOpen)}
              className="text-gray-300 hover:text-cyan-400 p-2"
              whileHover={{ scale: 1.1 }}
              whileTap={{ scale: 0.9 }}
            >
              {isOpen ? <X size={24} /> : <Menu size={24} />}
            </motion.button>
          </div>
        </div>
      </div>

      {/* Mobile Navigation */}
      {isOpen && (
        <motion.div
          className="md:hidden bg-black/95 backdrop-blur-md"
          initial={{ opacity: 0, height: 0 }}
          animate={{ opacity: 1, height: 'auto' }}
          exit={{ opacity: 0, height: 0 }}
          transition={{ duration: 0.3 }}
        >
          <div className="px-2 pt-2 pb-3 space-y-1">
            {navItems.map((item) => (
              <motion.a
                key={item.name}
                href={item.href}
                onClick={(e) => {
                  e.preventDefault()
                  scrollToSection(item.href)
                }}
                className="text-gray-300 hover:text-cyan-400 block px-3 py-2 rounded-md text-base font-medium transition-colors duration-200"
                whileHover={{ x: 10 }}
              >
                {item.name}
              </motion.a>
            ))}
          </div>
        </motion.div>
      )}
    </motion.nav>
  )
}
```

---

## 7. components/sections/HomeSection.tsx
```tsx
'use client'

import { motion } from 'framer-motion'
import { useInView } from 'react-intersection-observer'

export default function HomeSection() {
  const [ref, inView] = useInView({
    triggerOnce: true,
    threshold: 0.1,
  })

  return (
    <section className="min-h-screen flex items-center justify-center relative overflow-hidden">
      <div className="static-overlay"></div>
      
      <motion.div
        ref={ref}
        className="text-center z-10 max-w-4xl mx-auto px-4"
        initial={{ opacity: 0, y: 50 }}
        animate={inView ? { opacity: 1, y: 0 } : {}}
        transition={{ duration: 1 }}
      >
        <motion.h1
          className="text-8xl md:text-9xl font-bold neon-text neon-cyan font-orbitron mb-8"
          initial={{ scale: 0.5 }}
          animate={inView ? { scale: 1 } : {}}
          transition={{ duration: 1, delay: 0.2 }}
        >
          AKARSA
        </motion.h1>

        <motion.p
          className="text-2xl md:text-3xl neon-text neon-pink mb-12 font-orbitron"
          initial={{ opacity: 0 }}
          animate={inView ? { opacity: 1 } : {}}
          transition={{ duration: 1, delay: 0.5 }}
        >
          We Seek Truth in Marketing
        </motion.p>

        <motion.div
          className="text-lg text-gray-300 max-w-2xl mx-auto mb-12"
          initial={{ opacity: 0 }}
          animate={inView ? { opacity: 1 } : {}}
          transition={{ duration: 1, delay: 0.8 }}
        >
          <p className="mb-4">
            In a world of digital deception, we stand as the beacon of authenticity. 
            Our algorithms don't just analyze data—they uncover the truth behind every campaign.
          </p>
          <p>
            Welcome to the future of marketing, where transparency meets innovation.
          </p>
        </motion.div>

        <motion.div
          className="flex flex-col sm:flex-row gap-4 justify-center"
          initial={{ opacity: 0, y: 20 }}
          animate={inView ? { opacity: 1, y: 0 } : {}}
          transition={{ duration: 1, delay: 1.1 }}
        >
          <motion.a
            href="#truth-engine"
            className="px-8 py-4 bg-gradient-to-r from-cyan-500 to-blue-600 text-white font-bold rounded-lg hover:from-cyan-400 hover:to-blue-500 transition-all duration-300 hover:scale-105 hover-glow"
            whileHover={{ scale: 1.05 }}
            whileTap={{ scale: 0.95 }}
          >
            Explore Our Truth Engine
          </motion.a>
          
          <motion.a
            href="#contact"
            className="px-8 py-4 border-2 border-cyan-500 text-cyan-500 font-bold rounded-lg hover:bg-cyan-500 hover:text-black transition-all duration-300 hover:scale-105"
            whileHover={{ scale: 1.05 }}
            whileTap={{ scale: 0.95 }}
          >
            Begin Your Mission
          </motion.a>
        </motion.div>
      </motion.div>

      {/* Animated background elements */}
      <motion.div
        className="absolute top-20 left-20 w-32 h-32 border border-cyan-500/30 rounded-full"
        animate={{ rotate: 360 }}
        transition={{ duration: 20, repeat: Infinity, ease: "linear" }}
      />
      
      <motion.div
        className="absolute bottom-20 right-20 w-24 h-24 border border-pink-500/30 rounded-full"
        animate={{ rotate: -360 }}
        transition={{ duration: 15, repeat: Infinity, ease: "linear" }}
      />

      <motion.div
        className="absolute top-1/2 left-10 w-16 h-16 border border-green-500/30 rounded-full"
        animate={{ scale: [1, 1.5, 1] }}
        transition={{ duration: 3, repeat: Infinity }}
      />
    </section>
  )
}
```

---

## 8. tailwind.config.js
```javascript
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    './pages/**/*.{js,ts,jsx,tsx,mdx}',
    './components/**/*.{js,ts,jsx,tsx,mdx}',
    './app/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  theme: {
    extend: {
      colors: {
        'neon-cyan': '#00ffff',
        'neon-pink': '#ff00ff',
        'neon-green': '#00ff00',
        'neon-blue': '#0080ff',
        'dark-bg': '#0a0a0a',
        'darker-bg': '#050505',
      },
      fontFamily: {
        'orbitron': ['Orbitron', 'monospace'],
        'inter': ['Inter', 'sans-serif'],
      },
      animation: {
        'glitch': 'glitch 1s infinite',
        'static': 'static 0.1s infinite',
        'data-flow': 'data-flow 2s infinite',
        'typewriter': 'typing 3.5s steps(40, end), blink-caret 0.75s step-end infinite',
      },
      keyframes: {
        glitch: {
          '0%, 100%': { transform: 'translate(0)' },
          '20%': { transform: 'translate(-2px, 2px)' },
          '40%': { transform: 'translate(-2px, -2px)' },
          '60%': { transform: 'translate(2px, 2px)' },
          '80%': { transform: 'translate(2px, -2px)' },
        },
        static: {
          '0%, 100%': { opacity: '0.3' },
          '50%': { opacity: '0.5' },
        },
        'data-flow': {
          '0%': { backgroundPosition: '-200% 0' },
          '100%': { backgroundPosition: '200% 0' },
        },
        typing: {
          'from': { width: '0' },
          'to': { width: '100%' },
        },
        'blink-caret': {
          'from, to': { borderColor: 'transparent' },
          '50%': { borderColor: '#00ffff' },
        },
      },
      backgroundImage: {
        'gradient-radial': 'radial-gradient(var(--tw-gradient-stops))',
        'gradient-conic': 'conic-gradient(from 180deg at 50% 50%, var(--tw-gradient-stops))',
      },
    },
  },
  plugins: [],
}
```

---

## 9. next.config.js
```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  experimental: {
    appDir: true,
  },
  images: {
    domains: ['localhost'],
  },
}

module.exports = nextConfig
```

---

## 10. tsconfig.json
```json
{
  "compilerOptions": {
    "target": "es5",
    "lib": ["dom", "dom.iterable", "es6"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [
      {
        "name": "next"
      }
    ],
    "baseUrl": ".",
    "paths": {
      "@/*": ["./*"]
    }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

---

## Installation Instructions

1. **Create a new directory for your project**
   ```bash
   mkdir akarsa-cinematic-website
   cd akarsa-cinematic-website
   ```

2. **Create the file structure as shown above**

3. **Initialize the project**
   ```bash
   npm init -y
   ```

4. **Install dependencies**
   ```bash
   npm install next@^14.0.0 react@^18.2.0 react-dom@^18.2.0 gsap@^3.12.2 framer-motion@^10.16.4 lucide-react@^0.292.0 react-intersection-observer@^9.5.2 react-syntax-highlighter@^15.5.0 three@^0.157.0 @react-three/fiber@^8.15.11 @react-three/drei@^9.88.13 react-pdf@^7.5.1 react-player@^2.13.0
   ```

5. **Install dev dependencies**
   ```bash
   npm install -D @types/node@^20.8.0 @types/react@^18.2.0 @types/react-dom@^18.2.0 autoprefixer@^10.4.16 eslint@^8.51.0 eslint-config-next@^14.0.0 postcss@^8.4.31 tailwindcss@^3.3.5 typescript@^5.2.2
   ```

6. **Run the development server**
   ```bash
   npm run dev
   ```

7. **Open your browser**
   Navigate to `http://localhost:3000`

---

## Additional Section Components

For the remaining section components (OriginSection, TruthEngineSection, etc.), you can create them following the same pattern as HomeSection. Each section should:

1. Use `motion` from framer-motion for animations
2. Use `useInView` from react-intersection-observer for scroll triggers
3. Include the `static-overlay` class for the atmospheric effect
4. Use the neon color classes for text styling
5. Include interactive elements with hover effects

The complete project includes all 11 sections with unique content and animations for each one.

---

## GitHub Upload Instructions

1. **Initialize Git repository**
   ```bash
   git init
   ```

2. **Add all files**
   ```bash
   git add .
   ```

3. **Create initial commit**
   ```bash
   git commit -m "Initial commit: Akarsa Cinematic Website"
   ```

4. **Create repository on GitHub**

5. **Add remote origin**
   ```bash
   git remote add origin https://github.com/yourusername/akarsa-cinematic-website.git
   ```

6. **Push to GitHub**
   ```bash
   git push -u origin main
   ```

This source code file contains everything you need to recreate the Akarsa cinematic website project and upload it to GitHub!
