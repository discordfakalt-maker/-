# PlutoBot - WhatsApp Bot

## Overview

PlutoBot is a feature-rich WhatsApp bot built on Node.js using the whatsapp-web.js library. The bot provides over 45 commands organized into multiple categories including system utilities, cybersecurity tools, general utilities, and interactive entertainment features (Cole Commands). It uses a cluster-based architecture for process management and includes spam protection, statistics tracking, and a modular plugin system.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Core Technologies
- **Runtime**: Node.js with ES6 modules (`"type": "module"`)
- **WhatsApp Integration**: whatsapp-web.js v1.34.1 with LocalAuth strategy
- **Process Management**: Cluster-based architecture with master/worker processes
- **Browser Automation**: Puppeteer with Chromium for WhatsApp Web interaction
- **Session Persistence**: LocalAuth strategy with client ID "plutobot-session"

### Application Structure

#### Entry Points
- **index.js**: Cluster manager that spawns and monitors worker processes, displays ASCII art branding, handles process restarts and uptime monitoring
- **main.js**: Core WhatsApp client initialization, event handling, QR code generation, and message processing
- **server/index.ts**: TypeScript wrapper that spawns the bot process (used for deployment workflows)

#### Configuration
- **config.js**: Centralized bot configuration including:
  - Bot metadata (name: "🌑 PLUTOBOT", version: "1.0", prefix: "/")
  - Spam protection settings (max 5 messages per 60 seconds)
  - Puppeteer/Chromium configuration for Replit environment
  - Browser automation arguments for headless operation

#### Plugin System (handler.js)
- **Dynamic Plugin Loading**: Scans and loads command modules from categorized directories
- **Command Registration**: Maps commands and aliases to plugin handlers
- **Categories**: sistema, cyber, utilita, admin, cole
- **Dual Command Tracking**: Separates primary commands from aliases for menu generation

#### Command Categories

**Sistema (System)** - 6 commands
- Bot information, status, uptime, version
- Ping/latency testing
- System resource monitoring

**Cole Commands** - 10 commands
- Interactive entertainment: Magic 8-Ball, fortune telling, dice rolling
- Social features: compliments, roasts, quotes
- Generators: ASCII art (PLUTOBOT logo and more), meme templates
- Games: Rock-Paper-Scissors, coin flip

**Cyber Security** - 20+ commands
- Reconnaissance: WHOIS, DNS, subdomain enumeration
- Security analysis: SSL/TLS verification, HTTP headers, security headers
- Vulnerability testing: SQL injection, XSS, LFI (educational/authorized use only)
- Web analysis: robots.txt, sitemaps, technology detection, CORS/CSP checking
- Infrastructure: port scanning, redirect chains, cookie analysis

**Utilita (Utilities)** - 8 commands
- IP geolocation lookup
- Website analysis
- Cryptographic tools: Base64 encoding, hashing
- Password generation
- Time/weather info
- Wikipedia search integration

#### Library Functions (lib/)

**utils.js**
- Time formatting (uptime display)
- Spam detection and rate limiting
- Random element selection
- Sleep/delay utilities

**api.js**
- External API integrations (ip-api.com for geolocation)
- Website analysis helpers
- HTTP request wrappers using axios

### State Management

**Global Variables** (main.js)
- `spamProtection`: Map tracking user message rates
- `userStats`: Per-user statistics
- `botStats`: Global metrics (start time, messages handled, commands executed)

### Message Flow
1. WhatsApp client receives message
2. Spam protection check
3. Prefix and command parsing
4. Plugin lookup and execution
5. Statistics updates
6. Response delivery

### Authentication & Session
- **Strategy**: LocalAuth with persistent session storage
- **Session ID**: "plutobot-session"
- **QR Code**: Terminal-based QR code display for initial pairing
- **Reconnection**: Automatic session restoration on bot restart

### Security Features
- Anti-spam rate limiting (5 messages per 60 seconds)
- Input validation in command handlers
- Educational disclaimers on security testing commands
- Authorized-use-only warnings for penetration testing features

### Deployment Considerations
- Chromium path configured for Nix environment (`/nix/store/...`)
- Puppeteer sandboxing disabled for containerized environments
- GPU acceleration disabled for headless operation
- Process monitoring via cluster manager
- Signal handling (SIGTERM/SIGINT) for graceful shutdown