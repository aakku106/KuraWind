<!-- @format -->

# 🦊 KuraWind - Real-Time Messenger

A modern, mobile-first messaging application built with React and real-time capabilities powered by Ably. Inspired by Naruto's Nine-Tails (Kurama) with a beautiful orange theme and glassmorphism design.

## 🌐 Live Demo

**🚀 [Visit KuraWind](https://aakku106.github.io/KuraWind/)**

## ✨ Key Features

### 🔥 Real-Time Messaging

- **Instant messaging** between special users (`aakku` ↔ `ccn`)
- **Live message sync** across multiple devices/browsers
- **Ably integration** for reliable real-time communication
- **Automatic fallback** to local storage for other users

### 🎨 Modern UI/UX

- **Mobile-first design** with responsive layouts
- **Glassmorphism effects** with beautiful blur and transparency
- **6 Naruto-inspired themes** (Kurama Orange, Sasuke Purple, Naruto Blue, etc.)
- **Smooth animations** and transitions throughout
- **Lightning bolt indicators** (⚡) for real-time enabled chats

### 💬 Chat System

- **Modular chat components** for maintainability
- **Message persistence** with localStorage
- **Chat history management** with clear options
- **User-specific chat lists** with dynamic content
- **Message status indicators** (sent/delivered)
- **Auto-scroll** to latest messages

### 🛡️ User Management

- **Secure authentication** with form validation
- **User registration** with duplicate prevention
- **Session persistence** across browser refreshes
- **Multi-user support** with individual preferences

### ⚙️ Customization

- **Theme switching** with 6 beautiful options
- **Settings management** with organized categories
- **Profile customization** with user avatars
- **Notification preferences**

## 🏗️ Architecture

### 📁 Project Structure

```
src/
├── Components/           # React components
│   ├── Chat/            # Modular chat components
│   │   ├── ChatHeader.jsx      # Chat header with back button
│   │   ├── MessageBubble.jsx   # Individual message display
│   │   ├── MessageInput.jsx    # Message composition
│   │   ├── MessagesList.jsx    # Messages container
│   │   └── index.js            # Barrel exports
│   ├── Settings/        # Settings components
│   │   └── General.jsx         # Theme and general settings
│   ├── Chat.jsx                # Main chat orchestrator
│   ├── Home.jsx                # Dashboard with chat lists
│   ├── Login.jsx               # Authentication form
│   ├── NewUser.jsx             # User registration
│   ├── Navigations.jsx         # Bottom navigation dock
│   ├── Settings.jsx            # Settings main page
│   └── Spinner.jsx             # Loading components
├── Data/                # Data management
│   ├── ablyService.js          # Real-time messaging service
│   ├── chats.js                # Chat lists and user-specific data
│   ├── messages.js             # Message storage and management
│   └── Users.js                # User authentication data
├── Styles/              # CSS styling
│   ├── Style.css               # Main styles with themes
│   ├── Settings.css            # Settings page styles
│   ├── General.css             # Theme picker styles
│   ├── Navigations.css         # Navigation dock styles
│   └── Spinner.css             # Loading animations
├── validation/          # Form validation
│   └── userSchema.js           # Zod schemas for forms
└── assets/              # Static assets
    └── favicon-package/        # App icons and manifest
```

### 🔧 Core Technologies

- **React 19.1.1** - Modern UI library with hooks
- **Vite 7.1.2** - Fast build tool and dev server
- **Ably 2.12.0** - Real-time messaging infrastructure
- **React Hook Form 7.62.0** - Form handling and validation
- **Zod 4.1.5** - TypeScript-first schema validation
- **React Icons 5.5.0** - Beautiful icon components
- **CSS3** - Modern styling with custom properties

## 🚀 Getting Started

### Prerequisites

- **Node.js** (version 16 or higher)
- **npm** or **yarn**
- **Git**

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/aakku106/KuraWind.git
   cd KuraWind/Kura
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Set up environment variables**

   ```bash
   # Create .env file (already exists)
   # VITE_ABLY_API_KEY is already configured
   ```

4. **Start development server**

   ```bash
   npm run dev
   ```

5. **Open in browser**
   ```
   http://localhost:5173/KuraWind/
   ```

### 🏗️ Build for Production

```bash
# Build the application
npm run build

# Preview production build
npm run preview

# Deploy to GitHub Pages
npm run deploy
```

## 👥 User Accounts

### 🔐 Pre-configured Users

| Username | Password | Special Features               |
| -------- | -------- | ------------------------------ |
| `aakku`  | `@aakku` | ⚡ Real-time chat with `ccn`   |
| `ccn`    | `@ccn`   | ⚡ Real-time chat with `aakku` |

### ➕ Creating New Users

- Register through the "Sign up" flow
- New users get default chat lists
- No real-time features (only `aakku` ↔ `ccn`)

## ⚡ Real-Time Messaging

### How It Works

1. **Ably Service** (`src/Data/ablyService.js`) manages connections
2. **Channel-based** communication using user IDs
3. **Automatic subscription** when opening real-time chats
4. **Message broadcasting** to all connected clients
5. **Local storage backup** for persistence

### Testing Real-Time

1. Open **two browsers** (or incognito mode)
2. Login as `aakku` in first browser
3. Login as `ccn` in second browser
4. Open the chat between them
5. Send messages - they appear **instantly**! ⚡

### Real-Time Features

- ✅ **Instant message delivery**
- ✅ **Multi-device synchronization**
- ✅ **Connection state management**
- ✅ **Automatic reconnection**
- ✅ **Fallback to local storage**

## 🎨 Theme System

### Available Themes

1. **🦊 Kurama Orange** (Default)

   - Primary: `#ff7849` (Fiery Orange)
   - Accent: `#f39c12` (Golden Yellow)

2. **⚡ Sasuke Purple**

   - Primary: `#6b46c1` (Deep Purple)
   - Accent: `#3b82f6` (Electric Blue)

3. **🌀 Naruto Blue**

   - Primary: `#3b82f6` (Bright Blue)
   - Accent: `#f59e0b` (Golden Yellow)

4. **🌸 Sakura Pink**

   - Primary: `#ec4899` (Soft Pink)
   - Accent: `#f97316` (Coral Orange)

5. **⚔️ Kakashi Silver**

   - Primary: `#64748b` (Cool Silver)
   - Accent: `#06b6d4` (Cyan Blue)

6. **🔴 Itachi Crimson**
   - Primary: `#dc2626` (Deep Red)
   - Accent: `#f59e0b` (Golden Yellow)

### Theme Implementation

- **CSS Custom Properties** for dynamic theming
- **localStorage persistence** for user preferences
- **Smooth transitions** between theme changes
- **Applied globally** across all components

## 📱 Component Details

### 🏠 Home Component (`src/Components/Home.jsx`)

- **Dashboard** with tabbed navigation
- **Dynamic chat lists** based on current user
- **Real-time indicators** for special chats
- **Friend management** system
- **Settings integration**

### 💬 Chat System

#### Chat Component (`src/Components/Chat.jsx`)

- **Main orchestrator** for chat functionality
- **Ably service initialization** per chat
- **Real-time message handling**
- **Memory management** with cleanup

#### ChatHeader Component (`src/Components/Chat/ChatHeader.jsx`)

- **Navigation** with back button
- **User status** display (online/offline)
- **Chat actions** (clear history)
- **Responsive design**

#### MessagesList Component (`src/Components/Chat/MessagesList.jsx`)

- **Message container** with scroll management
- **Loading states** (only on initial load)
- **Auto-scroll** to latest messages
- **Empty state** handling

#### MessageBubble Component (`src/Components/Chat/MessageBubble.jsx`)

- **Individual message** rendering
- **Sent/received** styling differences
- **Timestamp formatting**
- **Message status** indicators

#### MessageInput Component (`src/Components/Chat/MessageInput.jsx`)

- **Message composition** with form handling
- **Send button** state management
- **Emoji button** placeholder
- **Attachment** button placeholder

### ⚙️ Settings System

#### Settings Component (`src/Components/Settings.jsx`)

- **Main settings** navigation
- **User profile** display
- **Settings categories** organization
- **Navigation** between sections

#### General Settings (`src/Components/Settings/General.jsx`)

- **Theme picker** with previews
- **Settings toggles** for preferences
- **Visual feedback** for selections
- **Persistent** theme storage

### 🔐 Authentication

#### Login Component (`src/Components/Login.jsx`)

- **Form validation** with React Hook Form
- **Error handling** with user feedback
- **Secure authentication** flow
- **Session management**

#### NewUser Component (`src/Components/NewUser.jsx`)

- **User registration** form
- **Validation** with Zod schemas
- **Duplicate prevention**
- **Success feedback**

### 🧭 Navigation

#### Navigations Component (`src/Components/Navigations.jsx`)

- **Bottom dock** navigation
- **Active state** indicators
- **Badge counts** for unread messages
- **Smooth animations**

## 💾 Data Management

### 📨 Messages (`src/Data/messages.js`)

- **Local storage** integration
- **Message persistence** across sessions
- **Real-time sync** with Ably
- **CRUD operations** for messages
- **Data cleanup** functions

### 👥 Users (`src/Data/Users.js`)

- **User authentication** data
- **Credential validation**
- **User management** functions
- **Session handling**

### 💬 Chats (`src/Data/chats.js`)

- **User-specific** chat lists
- **Real-time chat** identification
- **Dynamic content** based on user
- **Friend management**

### ⚡ Ably Service (`src/Data/ablyService.js`)

- **Real-time messaging** infrastructure
- **Connection management**
- **Channel subscriptions**
- **Message broadcasting**
- **Error handling** and fallbacks

## 🎨 Styling System

### 🖌️ Design Philosophy

- **Mobile-first** responsive design
- **Glassmorphism** aesthetic with blur effects
- **Smooth animations** and micro-interactions
- **Consistent spacing** and typography
- **Accessible** color contrasts

### 📐 CSS Architecture

- **Custom properties** for theming
- **Modular stylesheets** per component
- **Responsive breakpoints** for all devices
- **Animation keyframes** for smooth UX
- **Glass effects** with backdrop-filter

### 🎭 Visual Features

- **Blur backgrounds** with transparency
- **Gradient accents** throughout UI
- **Smooth transitions** on all interactions
- **Loading animations** with CSS keyframes
- **Status indicators** with color coding

## 🔒 Security Features

### 🛡️ Data Protection

- **Environment variables** for API keys
- **Client-side validation** with Zod
- **Secure authentication** flow
- **Local storage** encryption considerations
- **Input sanitization**

### 🔐 API Security

- **Ably API key** stored in environment
- **Rate limiting** through Ably
- **Channel security** with user validation
- **Error handling** without data exposure

## 🚀 Deployment

### 📦 Build Process

1. **Vite bundling** with optimization
2. **Asset optimization** and minification
3. **Code splitting** for performance
4. **Environment variable** injection

### 🌐 GitHub Pages Deployment

- **Automated deployment** with `gh-pages`
- **Production builds** with `npm run deploy`
- **Base path configuration** for GitHub Pages
- **Asset serving** with correct paths

### 🔄 CI/CD Pipeline

```bash
# Build and deploy in one command
npm run deploy

# Manual steps
npm run build        # Create production build
gh-pages -d dist    # Deploy to GitHub Pages
```

## 📊 Performance Optimizations

### ⚡ Speed Enhancements

- **Lazy loading** for route components
- **Code splitting** with dynamic imports
- **Optimized bundles** with Vite
- **Efficient re-renders** with React hooks
- **Image optimization** for favicons

### 💨 Loading Strategy

- **Suspense boundaries** for lazy components
- **Loading states** with custom spinners
- **Skeleton screens** for better UX
- **Progressive enhancement**

## 🧪 Testing the Application

### 🔍 Manual Testing Checklist

#### Authentication

- [ ] Login with valid credentials
- [ ] Login with invalid credentials
- [ ] Register new user
- [ ] Session persistence on refresh
- [ ] Logout functionality

#### Real-Time Messaging

- [ ] Login as `aakku` and `ccn` in different browsers or devices
- [ ] Send messages between them
- [ ] Verify instant delivery
- [ ] Test connection recovery
- [ ] Check message persistence

#### Theme System

- [ ] Switch between all 6 themes
- [ ] Verify theme persistence
- [ ] Check theme application across components
- [x] Test responsive design

#### Chat Features

- [ ] Send and receive messages
- [ ] Clear chat history
- [ ] Auto-scroll functionality
- [ ] Message timestamps
- [x] Loading states

## 🛠️ Development

### 📋 Available Scripts

```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run preview      # Preview production build
npm run lint         # Run ESLint
npm run deploy       # Deploy to GitHub Pages
```

### 🔧 Development Setup

- **Hot Module Replacement** (HMR) with Vite
- **ESLint** for code quality
- **React DevTools** compatible
- **Browser debugging** with source maps

### 📝 Code Style

- **Consistent formatting** with ESLint
- **Component organization** with barrel exports
- **Hook-based** architecture
- **Functional components** throughout

## 🤝 Contributing

### 📋 Development Guidelines

1. **Follow existing** code patterns
2. **Write tests** for new features
3. **Update documentation** for changes
4. **Test real-time** functionality thoroughly
5. **Maintain mobile-first** approach

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Author

**Adarasha** ([@aakku106](https://github.com/aakku106))

- 🌐 **Live Demo**: [KuraWind Messenger](https://aakku106.github.io/KuraWind/)
- 📧 **Contact**: [GitHub Profile](https://github.com/aakku106)

## 🙏 Acknowledgments

- **Naruto/Kurama** inspiration for the theme and name
- **Ably** for reliable real-time messaging infrastructure
- **Vite** for amazing development experience
- **React** community for excellent documentation
- **CSS Glassmorphism** design trends

---

**🦊 Built with passion and the power of the Nine-Tails! Dattebayo!** 🔥

\_Made with ❤️ and lots of ☕ by Adarasha
