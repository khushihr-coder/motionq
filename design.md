# MotionQ - Design Document

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     User Interface Layer                     │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │   Pages  │  │Components│  │  Hooks   │  │  Utils   │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
                            │
┌─────────────────────────────────────────────────────────────┐
│                   Application Layer                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │   i18n   │  │  State   │  │  Router  │  │Analytics │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
                            │
┌─────────────────────────────────────────────────────────────┐
│                   Processing Layer                           │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │MediaPipe │  │  Speech  │  │  Vision  │  │  Gesture │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
                            │
┌─────────────────────────────────────────────────────────────┐
│                     Hardware Layer                           │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                  │
│  │  Webcam  │  │Microphone│  │  Display │                  │
│  └──────────┘  └──────────┘  └──────────┘                  │
└─────────────────────────────────────────────────────────────┘
```

### Technology Stack

#### Frontend Framework
- **Next.js 14.2.33**: React framework with App Router
- **React 18.2.0**: UI library
- **TypeScript 5**: Type-safe development

#### Styling
- **Tailwind CSS 4.1.9**: Utility-first CSS framework
- **Radix UI**: Accessible component primitives
- **Geist Font**: Typography (Sans & Mono)
- **Lucide React**: Icon library

#### Computer Vision & AI
- **MediaPipe 0.4.1633559619**: Face mesh detection
- **Face-API.js 0.22.2**: Facial recognition
- **TensorFlow.js**: Machine learning models

#### Internationalization
- **i18next 23.7.6**: Translation framework
- **react-i18next 13.5.0**: React bindings
- **i18next-browser-languagedetector**: Auto language detection
- **i18next-http-backend**: Translation file loading

#### Voice & Speech
- **Vosk-browser 0.0.8**: Speech recognition
- **Web Speech API**: Text-to-speech

#### State Management
- **React Hooks**: useState, useEffect, useRef, useCallback
- **Context API**: Global state (language, theme)

#### Form Management
- **React Hook Form 7.60.0**: Form handling
- **Zod 3.25.67**: Schema validation
- **@hookform/resolvers 3.10.0**: Form validation

#### Analytics
- **@vercel/analytics**: Usage tracking

## Component Architecture

### Core Components

#### 1. Navigation Component
**Location**: `components/navigation.tsx`

**Purpose**: Main navigation menu with language switcher

**Features**:
- Responsive design (mobile/desktop)
- Language toggle (EN/HI/MR)
- Active route highlighting
- Accessibility support

**Props**:
```typescript
interface NavigationProps {
  // No props - uses global language context
}
```

#### 2. Chatbot Component
**Location**: `components/Chatbot.tsx`

**Purpose**: AI-powered conversational assistant

**Features**:
- Multi-language support (EN/HI)
- Voice input/output
- Automatic language detection
- Context-aware responses
- Persistent chat history

**State**:
```typescript
interface Message {
  id: string
  text: string
  isUser: boolean
  timestamp: Date
  language?: string
}

interface ChatbotState {
  isOpen: boolean
  messages: Message[]
  inputText: string
  isLoading: boolean
  chatLanguage: 'en' | 'hi'
}
```

#### 3. UnifiedVoiceButton Component
**Location**: `components/UnifiedVoiceButton.tsx`

**Purpose**: Voice command interface with language selection

**Features**:
- Language selection (EN/HI/MR)
- Voice recognition toggle
- Real-time transcript display
- Visual feedback for active state

**State**:
```typescript
interface VoiceButtonState {
  lang: 'en' | 'hi' | 'mr'
  isListening: boolean
  transcript: string
}
```

#### 4. Face Mesh Tracker Component
**Location**: `components/face-mesh-tracker.tsx`

**Purpose**: MediaPipe-based face detection and landmark tracking

**Features**:
- 468 facial landmark detection
- Real-time face mesh overlay
- Smile detection
- Mouth aspect ratio calculation
- Event emission for gestures

**State**:
```typescript
interface FaceMeshState {
  running: boolean
  modelReady: boolean
  faceDetected: boolean
}
```

#### 5. Face Landmarker Tracker Component
**Location**: `components/face-landmarker-tracker.tsx`

**Purpose**: Advanced eye tracking with calibration

**Features**:
- Iris position tracking (left/right)
- 5-point calibration system
- Cursor position mapping
- Smoothing algorithm (5-frame history)
- Sensitivity adjustment

**State**:
```typescript
interface CalibrationPoint {
  x: number
  y: number
  screenX: number
  screenY: number
}

interface TrackerState {
  isWebcamActive: boolean
  isCalibrating: boolean
  calibrationComplete: boolean
  currentCalibrationPoint: number
  eyeTrackingActive: boolean
  faceDetected: boolean
  calibrationPoints: CalibrationPoint[]
  irisHistory: { x: number, y: number }[]
}
```

### UI Components (Radix-based)

Located in `components/ui/`:
- **Button**: Accessible button with variants
- **Card**: Container component with header/content
- **Input**: Form input with validation
- **Label**: Form label with accessibility
- **Textarea**: Multi-line text input
- **Tabs**: Tabbed interface
- **Progress**: Progress indicator
- **Badge**: Status badge
- **Scroll Area**: Scrollable container

## Page Structure

### 1. Home Page (`app/page.tsx`)
**Route**: `/`

**Sections**:
- Hero section with CTA
- Features grid (4 cards)
- Call-to-action section

**Key Features**:
- Multi-language support
- Responsive design
- Animated elements

### 2. Demo Page (`app/demo/page.tsx`)
**Route**: `/demo`

**Sections**:
- Hero section
- Demo video player
- Interactive webcam demo
- How to use guide
- Demo highlights
- CTA section

**Key Features**:
- Live webcam integration
- Face mesh visualization
- Eye tracking calibration
- Real-time status indicators

### 3. Problem Page (`app/problem/page.tsx`)
**Route**: `/problem`

**Sections**:
- Hero section
- Statistics cards (4 metrics)
- Impact details (basic tasks, education)
- Current solutions analysis
- CTA section

### 4. Solution Page (`app/solution/page.tsx`)
**Route**: `/solution`

**Sections**:
- Hero with badges
- How it works (5 steps)
- Technology stack
- Key features (4 categories)
- CTA section

### 5. Download Page (`app/download/page.tsx`)
**Route**: `/download`

**Sections**:
- Hero section
- Platform downloads (Windows/macOS/Linux)
- System requirements
- Installation guides (tabbed)
- Troubleshooting
- Help section

**Key Features**:
- Platform detection
- File download handling
- Tabbed installation guides

### 6. Team Page (`app/team/page.tsx`)
**Route**: `/team`

**Sections**:
- Hero section
- Mission statement
- Team members (6 profiles)
- Community section
- Contact form

### 7. Results Page (`app/results/page.tsx`)
**Route**: `/results`

**Sections**:
- Hero with badges
- Performance metrics
- Analysis (accuracy, response times)
- User feedback (testimonials)
- Study methodology
- Improvements made
- CTA section

### 8. Privacy Page (`app/privacy/page.tsx`)
**Route**: `/privacy`

**Sections**:
- Hero with badges
- Privacy priority (4 categories)
- Accessibility standards
- Security & permissions
- Contact section

### 9. Login Page (`app/login/page.tsx`)
**Route**: `/login`

**Features**:
- Demo account quick access
- Email/password form
- Remember me checkbox
- Forgot password link
- Sign up link

### 10. Register Page (`app/register/page.tsx`)
**Route**: `/register`

**Features**:
- Multi-field registration form
- Password confirmation
- Terms acceptance
- Newsletter opt-in
- Social login options

## Data Flow

### Eye Tracking Flow

```
Camera Feed
    ↓
MediaPipe Face Mesh
    ↓
Iris Landmark Detection (474-477, 469-472)
    ↓
Position Calculation (average left/right iris)
    ↓
Smoothing Algorithm (5-frame history)
    ↓
Calibration Mapping (5-point grid)
    ↓
Screen Coordinate Calculation
    ↓
Cursor Position Update
```

### Voice Command Flow

```
Microphone Input
    ↓
Vosk Speech Recognition
    ↓
Transcript Generation
    ↓
Language Detection
    ↓
Command Processing (voice-commands.ts)
    ↓
Action Execution (navigation, chatbot, etc.)
    ↓
Text-to-Speech Feedback
```

### Chatbot Flow

```
User Input (text/voice)
    ↓
Language Detection
    ↓
Message Processing
    ↓
Response Generation (rule-based)
    ↓
Message History Update
    ↓
Text-to-Speech Output
```

## State Management

### Global State (Context API)

#### Language Context
**Provider**: `app/providers/I18nProvider.tsx`

**State**:
```typescript
interface LanguageContext {
  language: 'en' | 'hi' | 'mr'
  setLanguage: (lang: 'en' | 'hi' | 'mr') => void
  t: (key: string) => string
}
```

**Usage**:
```typescript
const { language, setLanguage, t } = useLanguage()
```

### Local State (Component-level)

#### Face Tracking State
```typescript
interface FaceTrackingState {
  isWebcamActive: boolean
  webcamError: string | null
  isLoading: boolean
  mpActive: boolean
  faceDetected: boolean
  isCalibrating: boolean
  calibrationComplete: boolean
  eyeTrackingActive: boolean
}
```

#### Voice State
```typescript
interface VoiceState {
  isListening: boolean
  isSpeaking: boolean
  isSupported: boolean
  transcript: string
  language: string
}
```

## Hooks

### Custom Hooks

#### 1. useLanguage Hook
**Location**: `hooks/use-language.tsx`

**Purpose**: Access and manage application language

**Returns**:
```typescript
{
  language: 'en' | 'hi' | 'mr'
  setLanguage: (lang: 'en' | 'hi' | 'mr') => void
  t: (key: string) => string
}
```

#### 2. useSpeech Hook
**Location**: `hooks/use-speech.tsx`

**Purpose**: Speech recognition and synthesis

**Returns**:
```typescript
{
  isListening: boolean
  isSpeaking: boolean
  isSupported: boolean
  transcript: string
  startListening: (callback: (text: string) => void, lang: string) => void
  stopListening: () => void
  speak: (text: string, lang: string) => void
  stopSpeaking: () => void
  setLanguage: (lang: string) => void
}
```

## Algorithms

### 1. Iris Position Calculation

```typescript
function getIrisPosition(landmarks: any[]) {
  const LEFT_IRIS = [474, 475, 476, 477]
  const RIGHT_IRIS = [469, 470, 471, 472]
  
  const leftIrisX = LEFT_IRIS.reduce((sum, i) => 
    sum + landmarks[i].x, 0) / LEFT_IRIS.length
  const leftIrisY = LEFT_IRIS.reduce((sum, i) => 
    sum + landmarks[i].y, 0) / LEFT_IRIS.length
  
  const rightIrisX = RIGHT_IRIS.reduce((sum, i) => 
    sum + landmarks[i].x, 0) / RIGHT_IRIS.length
  const rightIrisY = RIGHT_IRIS.reduce((sum, i) => 
    sum + landmarks[i].y, 0) / RIGHT_IRIS.length
  
  return {
    x: (leftIrisX + rightIrisX) / 2,
    y: (leftIrisY + rightIrisY) / 2
  }
}
```

### 2. Smoothing Algorithm

```typescript
function smoothIrisPosition(x: number, y: number) {
  const SMOOTHING_FRAMES = 5
  
  irisHistory.push({ x, y })
  if (irisHistory.length > SMOOTHING_FRAMES) {
    irisHistory.shift()
  }
  
  const avgX = irisHistory.reduce((sum, p) => 
    sum + p.x, 0) / irisHistory.length
  const avgY = irisHistory.reduce((sum, p) => 
    sum + p.y, 0) / irisHistory.length
  
  return { x: avgX, y: avgY }
}
```

### 3. Screen Mapping Algorithm

```typescript
function mapIrisToScreen(irisX: number, irisY: number) {
  const sensitivity = 2.5
  const centerX = 0.5
  const centerY = 0.5
  
  const offsetX = (irisX - centerX) * sensitivity
  const offsetY = (irisY - centerY) * sensitivity
  
  return {
    x: Math.max(0, Math.min(
      window.innerWidth - 1,
      window.innerWidth / 2 + offsetX * window.innerWidth
    )),
    y: Math.max(0, Math.min(
      window.innerHeight - 1,
      window.innerHeight / 2 + offsetY * window.innerHeight
    ))
  }
}
```

### 4. Smile Detection Algorithm

```typescript
function detectSmile(landmarks: any[]) {
  const MOUTH_LEFT = 61
  const MOUTH_RIGHT = 291
  const MOUTH_TOP = 13
  const MOUTH_BOTTOM = 14
  
  const width = distance(
    landmarks[MOUTH_LEFT],
    landmarks[MOUTH_RIGHT]
  )
  const height = distance(
    landmarks[MOUTH_TOP],
    landmarks[MOUTH_BOTTOM]
  )
  
  const ratio = width / height
  const threshold = 2.0
  
  return ratio > threshold
}
```

### 5. Language Detection Algorithm

```typescript
function detectLanguage(text: string): 'en' | 'hi' {
  const hindiPattern = /[\u0900-\u097F]/
  const hindiWords = ["है", "हूं", "के", "में", "से", ...]
  const englishWords = ["the", "is", "are", "and", ...]
  
  if (hindiPattern.test(text)) return 'hi'
  
  const words = text.toLowerCase().split(" ")
  const hindiCount = words.filter(w => 
    hindiWords.includes(w)).length
  const englishCount = words.filter(w => 
    englishWords.includes(w)).length
  
  return hindiCount > englishCount ? 'hi' : 'en'
}
```

## Internationalization

### Translation Structure

**Location**: `public/locales/{lang}/translation.json`

**Supported Languages**:
- English (en)
- Hindi (hi)
- Marathi (mr)

**Translation Keys Structure**:
```json
{
  "navigation": { ... },
  "hero": { ... },
  "features": { ... },
  "cta": { ... },
  "problem": { ... },
  "solution": { ... },
  "demo": { ... },
  "download": { ... },
  "team": { ... },
  "results": { ... },
  "login": { ... },
  "register": { ... },
  "privacy": { ... }
}
```

### i18n Configuration

**Location**: `lib/i18n.ts`

```typescript
i18n
  .use(HttpBackend)
  .use(LanguageDetector)
  .use(initReactI18next)
  .init({
    fallbackLng: 'en',
    supportedLngs: ['en', 'hi', 'mr'],
    debug: false,
    interpolation: {
      escapeValue: false,
    },
    backend: {
      loadPath: '/locales/{{lng}}/translation.json',
    },
  })
```

## Voice Commands

### Command Structure

**Location**: `lib/voice-commands.ts`

**Command Categories**:
1. Navigation commands
2. Language switching
3. Chatbot interaction
4. System control

**Example Commands**:

**English**:
- "go to home" → Navigate to home page
- "open demo" → Navigate to demo page
- "switch to hindi" → Change language to Hindi
- "open chatbot" → Open chatbot interface

**Hindi**:
- "होम पर जाओ" → Navigate to home page
- "डेमो खोलो" → Navigate to demo page
- "अंग्रेजी में बदलो" → Change language to English
- "चैटबॉट खोलो" → Open chatbot interface

**Marathi**:
- "होम वर जा" → Navigate to home page
- "डेमो उघडा" → Navigate to demo page
- "इंग्रजी मध्ये बदला" → Change language to English
- "चॅटबॉट उघडा" → Open chatbot interface

## Styling System

### Tailwind Configuration

**Base Configuration**:
- Custom color palette
- Typography scale
- Spacing system
- Breakpoints (sm, md, lg, xl, 2xl)
- Animation utilities

### Design Tokens

**Colors**:
- Primary: Blue (#3B82F6)
- Secondary: Gray (#6B7280)
- Accent: Orange (#F97316)
- Success: Green (#10B981)
- Error: Red (#EF4444)
- Warning: Yellow (#F59E0B)

**Typography**:
- Font Family: Geist Sans, Geist Mono
- Font Sizes: xs, sm, base, lg, xl, 2xl, 3xl, 4xl, 5xl, 6xl
- Font Weights: 400, 500, 600, 700, 800

**Spacing**:
- Scale: 0, 1, 2, 3, 4, 5, 6, 8, 10, 12, 16, 20, 24, 32, 40, 48, 56, 64

### Component Variants

**Button Variants**:
- default: Primary background
- destructive: Red background
- outline: Transparent with border
- secondary: Gray background
- ghost: Transparent
- link: Text only

**Card Variants**:
- default: White background with border
- elevated: With shadow

## Performance Optimization

### Code Splitting
- Route-based code splitting (Next.js automatic)
- Dynamic imports for heavy components
- Lazy loading for images and videos

### Image Optimization
- Next.js Image component
- WebP format support
- Responsive images
- Lazy loading

### Caching Strategy
- Static asset caching
- Translation file caching
- MediaPipe model caching

### Bundle Optimization
- Tree shaking
- Minification
- Compression (gzip/brotli)

## Security Measures

### Client-Side Security
- No external data transmission
- Local-only processing
- Secure camera access
- No persistent biometric storage

### Content Security Policy
```
default-src 'self';
script-src 'self' 'unsafe-eval' 'unsafe-inline' cdn.jsdelivr.net;
style-src 'self' 'unsafe-inline';
img-src 'self' data: blob:;
media-src 'self' blob:;
connect-src 'self';
```

### Privacy Protection
- No analytics tracking (except Vercel Analytics)
- No third-party cookies
- No user profiling
- No data collection

## Error Handling

### Error Types

1. **Camera Errors**:
   - NotAllowedError: Permission denied
   - NotFoundError: No camera found
   - NotReadableError: Camera in use

2. **MediaPipe Errors**:
   - Model loading failure
   - Processing errors
   - Memory errors

3. **Voice Recognition Errors**:
   - Microphone access denied
   - Recognition failure
   - Language not supported

### Error Recovery

```typescript
try {
  // Operation
} catch (error) {
  if (error.name === 'NotAllowedError') {
    setError('Camera access denied')
  } else if (error.name === 'NotFoundError') {
    setError('No camera found')
  } else {
    setError('Failed to access camera')
  }
}
```

## Testing Strategy

### Unit Testing
- Component testing with Jest
- Hook testing with React Testing Library
- Utility function testing

### Integration Testing
- Page flow testing
- Component interaction testing
- API integration testing

### E2E Testing
- User journey testing
- Cross-browser testing
- Accessibility testing

### Performance Testing
- Lighthouse audits
- Core Web Vitals monitoring
- Load testing

## Deployment

### Build Process
```bash
npm run build
```

### Deployment Platform
- **Vercel**: Primary hosting
- **GitHub**: Source control
- **CDN**: Static asset delivery

### Environment Variables
```
NEXT_PUBLIC_VERCEL_URL=
NEXT_PUBLIC_ANALYTICS_ID=
```

### CI/CD Pipeline
1. Code push to GitHub
2. Automatic build trigger
3. Run tests
4. Build application
5. Deploy to Vercel
6. Run smoke tests

## Monitoring & Analytics

### Performance Monitoring
- Vercel Analytics
- Core Web Vitals tracking
- Error tracking

### User Analytics
- Page views
- User flows
- Feature usage

### Health Checks
- API availability
- CDN status
- Build status

## Accessibility Features

### WCAG 2.1 AA Compliance
- Keyboard navigation
- Screen reader support
- Focus indicators
- Color contrast ratios
- Alt text for images
- ARIA labels

### Assistive Technology Support
- Screen readers (NVDA, JAWS, VoiceOver)
- Keyboard-only navigation
- Voice control
- High contrast mode

## Browser Compatibility

### Supported Browsers
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

### Polyfills
- Web Speech API fallback
- MediaDevices API fallback
- IntersectionObserver polyfill

## File Structure

```
motionq/
├── app/
│   ├── demo/
│   │   └── page.tsx
│   ├── download/
│   │   └── page.tsx
│   ├── login/
│   │   └── page.tsx
│   ├── privacy/
│   │   └── page.tsx
│   ├── problem/
│   │   └── page.tsx
│   ├── providers/
│   │   └── I18nProvider.tsx
│   ├── register/
│   │   └── page.tsx
│   ├── results/
│   │   └── page.tsx
│   ├── solution/
│   │   └── page.tsx
│   ├── team/
│   │   └── page.tsx
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── components/
│   ├── ui/
│   │   ├── badge.tsx
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   ├── input.tsx
│   │   ├── label.tsx
│   │   ├── progress.tsx
│   │   ├── scroll-area.tsx
│   │   ├── tabs.tsx
│   │   └── textarea.tsx
│   ├── Chatbot.tsx
│   ├── face-landmarker-tracker.tsx
│   ├── face-mesh-tracker.tsx
│   ├── hindi-voice-assistant.tsx
│   ├── language-toggle.tsx
│   ├── LanguageSwitcher.tsx
│   ├── marathi-voice-assistant.tsx
│   ├── navigation.tsx
│   ├── theme-provider.tsx
│   ├── UnifiedVoiceButton.tsx
│   └── voice-assistant.tsx
├── hooks/
│   ├── use-language.tsx
│   └── use-speech.tsx
├── lib/
│   ├── i18n.ts
│   ├── utils.ts
│   └── voice-commands.ts
├── public/
│   ├── assets/
│   │   └── motionq-demo.mp4
│   ├── locales/
│   │   ├── en/
│   │   │   └── translation.json
│   │   ├── hi/
│   │   │   └── translation.json
│   │   └── mr/
│   │       └── translation.json
│   └── [images]
├── styles/
│   └── globals.css
├── components.json
├── next.config.mjs
├── package.json
├── postcss.config.mjs
├── README.md
└── tsconfig.json
```

## API Endpoints

### Internal APIs

#### Translation API
**Endpoint**: `/locales/{lang}/translation.json`  
**Method**: GET  
**Response**: JSON translation object

### External APIs

#### MediaPipe CDN
**Base URL**: `https://cdn.jsdelivr.net/npm/@mediapipe/`  
**Resources**:
- face_mesh@0.4.1633559619
- camera_utils@0.3.1640029074
- control_utils@0.6.1629159505
- drawing_utils@0.3.1620248257

#### Vosk CDN
**URL**: `https://cdn.jsdelivr.net/npm/vosk-browser/dist/bundle.min.js`

## Future Enhancements

### Technical Improvements
1. WebAssembly for faster processing
2. WebGPU for GPU acceleration
3. Progressive Web App (PWA) support
4. Offline mode with service workers
5. WebRTC for peer-to-peer features

### Feature Additions
1. Hand gesture recognition
2. Head movement controls
3. Custom gesture mapping UI
4. Multi-monitor support
5. Gaming controller emulation
6. VR/AR integration

### Platform Expansion
1. Native desktop applications (Electron)
2. Mobile applications (React Native)
3. Browser extensions
4. API for third-party integration

---

**Document Version**: 1.0  
**Last Updated**: February 15, 2026  
**Status**: Active  
**Owner**: MotionQ Team
