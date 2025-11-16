# PulseMind 🧠💙

<div align="center">
  <img src="public/PulseMindlogo.png" alt="PulseMind Logo" width="200"/>
  
  ### *Safe, Smart, Gradual: Your Path to Wellness Community*
  
  [![React](https://img.shields.io/badge/React-18+-blue.svg)](https://reactjs.org/)
  [![TypeScript](https://img.shields.io/badge/TypeScript-5+-blue.svg)](https://www.typescriptlang.org/)
  [![Node.js](https://img.shields.io/badge/Node.js-18+-green.svg)](https://nodejs.org/)
  [![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-green.svg)](https://www.mongodb.com/)
  
  **🏆 Built for IEEE Hackathon 2025**
</div>

---

## 🌟 The Problem We Solve

Traditional mental health platforms force users into open communities **before they're ready**, leading to:
- ❌ Exposure to toxic content during vulnerable moments
- ❌ Overwhelming social pressure for new users
- ❌ No accountability for harmful behavior
- ❌ Unsafe environments for minors

**PulseMind fixes this with a revolutionary Progressive Trust Ladder.**

---

## 🚀 Our Differentiator: Progressive Trust Ladder

Unlike other platforms, PulseMind **gradually unlocks community access** based on proven engagement and readiness:

### 📊 **4-Phase Journey**
```
Phase 1: AI-Only           → Safe 1-on-1 AI chat
Phase 2: Micro-Therapy     → Personalized therapy modules  
Phase 3: Community-Readonly → View posts, learn from others
Phase 4: Full-Access       → Post, chat, host events
```

### 🎯 **Readiness Scoring (0-100%)**
Calculated from:
- **30%** Session engagement (chat consistency)
- **25%** Therapy adoption (trying recommended therapies)
- **20%** Active engagement days (consistency matters)
- **15%** Mood stability (Sentiscope assessments)
- **10%** Community reputation (positive contributions)

### ✅ **Automatic Phase Advancement**
- **AI-Only → Micro-Therapy**: Complete Sentiscope + 2 chat sessions
- **Micro-Therapy → Community-Readonly**: Try 2 therapies + 3 active days
- **Community-Readonly → Full-Access**: 70%+ readiness + zero toxicity flags

**Result**: Users enter community spaces when emotionally ready, not just account-ready.

---

## 🛡️ Core Safety Features

### 🚫 **Real-Time Toxicity Prevention**
- **3-Tier Severity Detection**: High (self-harm, violence) → Medium (bullying) → Low (negativity)
- **Instant Blocking**: Toxic messages rejected before posting
- **Transparent Feedback**: Shows flagged words, educates users
- **Reputation System**: -10 points per violation, shadow ban after 3 flags
- **Content Logging**: All flagged content tracked for moderation

### 👶 **Guardian Consent for Minors**
- Age verification on signup
- Guardian email + consent checkbox required
- Traceable authorization for underage users
- Responsible onboarding flow

### � **Visual Readiness Meter**
- **4-Phase Staircase UI**: See exactly where you are in your journey
- **Real-Time Updates**: Auto-refreshes every 10 seconds + on tab focus
- **Next Milestone Display**: Clear guidance on what to do next
- **Stats Dashboard**: Sessions, therapies adopted, active days, reputation

---

## ✨ Complete Feature Set

### 🤖 **Chat with Pulse (AI Companion)**
- 24/7 mental health support via Gemini 2.5 Flash
- Context-aware conversations
- Voice-enabled responses (text-to-speech)
- Session tracking for readiness progression

### 🔬 **Sentiscope (Mood Assessment)**
- Quick 5-question mental state evaluation
- AI-powered therapy recommendations
- Mood stability scoring for phase advancement
- Historical tracking with visual calendar

### 🎧 **Multi-Modal Therapy System**
1. **Audio Therapy**
   - 12 motivational podcasts (Spotify embeds)
   - 9 curated audiobooks (Audible links)
   - Personalized playlists based on mood
   
2. **Physical Therapy**
   - Yoga routines for stress relief
   - Exercise videos for mood enhancement
   - Breathing exercises
   
3. **Laughing Therapy**
   - Comedy clips and sketches
   - Mood-boosting content
   - Laughter exercises
   
4. **Reading Therapy**
   - Mental wellness articles
   - Mindfulness guides
   - Personal growth resources

### 🌐 **Safe Community Features** (Unlocked at Full-Access)
- **Recommendations Board**: Share wellness tips (toxicity-filtered)
- **Event Hosting**: Create yoga sessions, meditation groups
- **Community Chat**: Real-time conversations with reputation tracking
- **Post Interactions**: Like/dislike system with engagement analytics

### 👨‍⚕️ **Professional Support**
- Doctor consultation booking
- Therapist directory
- Appointment management

### 🔐 **Authentication & Privacy**
- Google OAuth + Email/Password
- JWT-based secure sessions
- Privacy-first data handling
- Admin demo account for showcase

---

## 🛠️ Tech Stack

### **Frontend**
| Technology | Purpose |
|------------|---------|
| React 18 + TypeScript | Type-safe component architecture |
| Vite | Lightning-fast dev server & HMR |
| Tailwind CSS | Utility-first responsive styling |
| Framer Motion | Smooth animations & transitions |
| React Router v6 | Client-side routing |
| Axios | HTTP client for API calls |
| AOS | Scroll animations |
| Vanta.js | Interactive 3D backgrounds |

### **Backend**
| Technology | Purpose |
|------------|---------|
| Node.js + Express | RESTful API server |
| MongoDB Atlas | Cloud database |
| Mongoose | ODM for MongoDB |
| JWT | Stateless authentication |
| bcrypt | Password hashing |
| Google OAuth2 | Social authentication |

### **AI/ML Services**
- **Google Gemini 2.5 Flash**: Conversational AI for Chat with Pulse
- **Gemini Pro**: Therapy recommendations from Sentiscope analysis

### **Development Tools**
- ESLint + TypeScript for code quality
- PostCSS for CSS processing
- dotenv for environment management

---

## 🚀 Quick Start

### **Prerequisites**
- Node.js v18+ ([Download](https://nodejs.org/))
- npm (comes with Node.js)
- MongoDB Atlas account ([Sign up free](https://www.mongodb.com/cloud/atlas))
- Google Cloud account for OAuth ([Console](https://console.cloud.google.com/))

### **5-Minute Setup**

1️⃣ **Clone & Install**
```bash
git clone https://github.com/Kart-0010-0101/Pulsemind-ai.git
cd Pulsemind-ai
npm install
```

2️⃣ **Configure Environment**
```bash
# Copy example environment file
cp .env.example .env

# Edit .env with your credentials (see SETUP.md for detailed guide)
```

3️⃣ **Start Both Servers**
```bash
# Terminal 1: Backend (port 5000)
node server/server.js

# Terminal 2: Frontend (port 5173)
npm run dev
```

4️⃣ **Access the App**
- Frontend: `http://localhost:5173`
- Backend API: `http://localhost:5000`

### **🎬 Demo Account (For Judges/Reviewers)**
**Full-Access Admin Account**:
- **Email**: `admin@pulsemind.com`
- **Password**: `PulseMindAdmin2025!`
- **Features**: Instant 100% readiness, all features unlocked

💡 **Tip**: See [SETUP.md](./SETUP.md) for detailed configuration instructions.

---

## 📁 Project Structure

```
PulseMind/
├── src/
│   ├── components/              # Reusable UI components
│   │   ├── ReadinessMeter.tsx   # 🎯 4-phase staircase visualization
│   │   ├── MoodAssessment.tsx   # 🔬 Sentiscope assessment
│   │   ├── CommunityChat.tsx    # 💬 Real-time chat with toxicity filter
│   │   ├── GoogleOAuthButton.tsx
│   │   ├── AgeVerificationModal.tsx  # 👶 Guardian consent
│   │   ├── Calendar.tsx
│   │   └── Notifications.tsx
│   │
│   ├── pages/                   # Application routes
│   │   ├── Home.tsx
│   │   ├── Login.tsx / SignUp.tsx
│   │   ├── ProfilePage.tsx      # Shows ReadinessMeter
│   │   ├── Recommendations.tsx  # Community hub with gating
│   │   ├── AudioTherapy.tsx     # Podcasts + Audiobooks
│   │   ├── PhysicalTherapy.tsx
│   │   ├── LaughingTherapy.tsx
│   │   ├── ReadingTherapy.tsx
│   │   ├── CreateEvent.tsx
│   │   └── DoctorConsultation.tsx
│   │
│   ├── features/
│   │   ├── chat/
│   │   │   └── ChatWithPulse.tsx  # AI companion (Gemini)
│   │   └── voice/
│   │       └── voiceUtils.ts      # TTS utilities
│   │
│   ├── context/
│   │   └── AuthContext.tsx       # Global auth state
│   │
│   └── types/
│       └── index.ts              # TypeScript definitions
│
├── server/
│   └── server.js                 # Express API + MongoDB schemas
│       ├── User schema (readiness fields)
│       ├── FlaggedContent schema
│       ├── Progressive Trust endpoints
│       ├── Toxicity detection logic
│       └── Admin account handling
│
├── public/
│   ├── PulseMindlogo.png
│   └── images/
│
├── .env.example                  # Environment template
├── .gitignore
├── package.json
├── vite.config.ts
├── tailwind.config.js
├── tsconfig.json
├── README.md                     # This file
├── SETUP.md                      # Detailed setup guide
├── ARCHITECTURE.md               # System design
└── CONTRIBUTING.md               # Contribution guide
```

---

## 🎯 User Journey Walkthrough

### **New User Experience** (Progressive Trust in Action)

**Step 1: Sign Up & Phase 1 (AI-Only)**
```
✅ Create account (Email/Password or Google OAuth)
✅ View Profile → Readiness Meter shows: "Phase 1: AI-Only"
✅ Next Milestone: "Complete Sentiscope assessment"
✅ Access: Only Chat with Pulse available
```

**Step 2: Complete Sentiscope + Chat Sessions**
```
✅ Navigate to Sentiscope → Answer 5 mood questions
✅ AI analyzes responses → Recommends therapies
✅ Chat with Pulse 2 times → Trigger sessionCount
🎉 Phase advancement: AI-Only → Micro-Therapy
```

**Step 3: Therapy Adoption (Phase 2)**
```
✅ Visit Audio Therapy → Tracks adoption
✅ Visit Physical Therapy → +1 therapy adoption
✅ Continue for 3 active days
🎉 Phase advancement: Micro-Therapy → Community-Readonly
```

**Step 4: Reach 70% Readiness (Phase 3 → 4)**
```
✅ Readiness Score = 75% (sessions + therapies + engagement)
✅ Zero toxicity flags
🎉 Phase advancement: Community-Readonly → Full-Access
🚀 Unlock: Post recommendations, chat, host events
```

### **Admin Demo Flow** (For Judges)
1. Login: `admin@pulsemind.com` / `PulseMindAdmin2025!`
2. Profile shows: 100% readiness, Full-Access phase
3. Create a wellness recommendation (no gating)
4. Host a community event (yoga session)
5. Send messages in community chat
6. Access all therapy modules instantly

### **Testing Toxicity Prevention**
```bash
# In Community Chat, try sending:
"You're worthless and stupid"

# Expected: ❌ Message blocked
# Alert: "Contains inappropriate content. Flagged words: worthless, stupid"
# Backend: Reputation -10, toxicityFlags +1
```

---

## 🏗️ System Architecture

For detailed technical architecture, see [ARCHITECTURE.md](./ARCHITECTURE.md)

**Key Design Decisions**:
- **Stateless Backend**: JWT tokens for scalability
- **Real-time Readiness Calculation**: On-demand scoring prevents stale data
- **Client-side Polling**: 10-second intervals + visibility-change events
- **Modular Therapy System**: Easy to add new therapy types
- **Extensible Toxicity Detection**: Keyword-based now, ML-ready later

---

## 🤝 Contributing

We welcome contributions! See [CONTRIBUTING.md](./CONTRIBUTING.md) for:
- Code of Conduct
- Development workflow
- Pull request process
- Coding standards

**Quick Start for Contributors**:
```bash
# Fork repo, clone, create branch
git checkout -b feature/your-feature

# Make changes, test thoroughly
npm run dev
npm run build

# Commit with clear message
git commit -m "feat: add therapy recommendation engine"

# Push and create PR
git push origin feature/your-feature
```

---

## 🐛 Known Issues & Roadmap

### **Current Limitations**
- Toxicity detection is keyword-based (ML upgrade planned)
- Engagement days require manual date simulation for fast testing
- OAuth requires whitelisted origins (add tunnel URLs for demos)

### **Future Enhancements**
- [ ] ML-based toxicity detection (Perspective API)
- [ ] Advanced therapy recommendation engine
- [ ] Real-time analytics dashboard
- [ ] Mobile app (React Native)
- [ ] WebSocket for live community updates
- [ ] Multi-language support
- [ ] Therapist marketplace integration

---

## 📧 Contact & Support

**Developer**: Karthik B  
**Email**: karthik.b.college@gmail.com  
**GitHub**: [@Kart-0010-0101](https://github.com/Kart-0010-0101)  

**Issues**: [GitHub Issues](https://github.com/Kart-0010-0101/Pulsemind-ai/issues)  
**Documentation**: See `SETUP.md`, `ARCHITECTURE.md`, `CONTRIBUTING.md`

---

## 🙏 Acknowledgments

- **IEEE Hackathon 2025**: Thank you for the platform to showcase mental health innovation
- **Mental Health Community**: For insights on safe community design
- **Open Source Libraries**: React, Vite, Tailwind, Express, MongoDB, Google Gemini
- **Judges & Reviewers**: For your time and feedback

---

<div align="center">
  
### 🌟 **Star this repo if PulseMind inspired you!** 🌟

**Built with 💙 by Karthik B**  
*Cultivating trust before exposure, promoting growth before risk*

**PulseMind**: Supporting mental wellness, one phase at a time.

</div>
