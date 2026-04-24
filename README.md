# PrepWise - AI Mock Interview Platform

<div align="center">
  <br />
  <div>
    <img src="https://img.shields.io/badge/-Next.JS-black?style=for-the-badge&logoColor=white&logo=nextdotjs&color=black" alt="next.js" />
    <img src="https://img.shields.io/badge/-Vapi-white?style=for-the-badge&color=5dfeca" alt="vapi" />
    <img src="https://img.shields.io/badge/-Firebase-black?style=for-the-badge&logoColor=white&logo=firebase&color=DD2C00" alt="firebase" />
    <img src="https://img.shields.io/badge/-Tailwind_CSS-black?style=for-the-badge&logoColor=white&logo=tailwindcss&color=06B6D4" alt="tailwindcss" />
    <img src="https://img.shields.io/badge/-Google_Gemini-black?style=for-the-badge&logoColor=white&logo=google&color=4285F4" alt="gemini" />
  </div>

  <h3 align="center">PrepWise: Practice Job Interviews with AI Voice Agents</h3>

  <p align="center">
    An intelligent platform to prepare for job interviews using real-time AI voice conversations and instant AI-powered feedback.
  </p>
</div>

## 📋 Table of Contents

1. 🤖 [Introduction](#introduction)
2. ⚙️ [Tech Stack](#tech-stack)
3. 🔋 [Features](#features)
4. 🤸 [Quick Start](#quick-start)
5. 🛠️ [Environment Setup](#environment-setup)
6. 📁 [Project Structure](#project-structure)
7. 🔧 [Recent Improvements](#recent-improvements)
8. 🚀 [Deployment](#deployment)

## 🤖 Introduction

PrepWise is a comprehensive job interview preparation platform powered by AI voice agents. It leverages cutting-edge technologies including Vapi's voice AI, Google Gemini for intelligent question generation and feedback, and Firebase for secure data storage.

Whether you're preparing for your first interview or a senior-level position, PrepWise provides a realistic interview experience with instant, detailed feedback to help you improve your performance.

## ⚙️ Tech Stack

- **Frontend**: Next.js 15 with React 19, TypeScript
- **UI**: Tailwind CSS, shadcn/ui components
- **Backend**: Next.js Server Actions, Firebase Admin SDK
- **Authentication**: Firebase Authentication
- **Database**: Firestore (NoSQL)
- **AI Services**:
  - **Vapi**: Real-time voice AI agents for interviews
  - **Google Gemini**: Question generation and feedback analysis
- **Voice Processing**: Deepgram (transcription), 11Labs (text-to-speech)
- **Validation**: Zod
- **Notifications**: Sonner (toast notifications)

## 🔋 Features

✅ **User Authentication**: Secure sign-up and sign-in with Firebase Authentication

✅ **Interview Generation**: Generate mock interview questions using AI based on role and tech stack

✅ **Real-time Voice Interviews**: Conduct interviews with natural voice conversations powered by Vapi

✅ **AI Feedback**: Receive instant, detailed feedback on:
- Communication Skills
- Technical Knowledge
- Problem-Solving Ability
- Cultural & Role Fit
- Confidence & Clarity

✅ **Interview Dashboard**: View all your past interviews with scores and feedback

✅ **Interview Transcripts**: Full conversation transcripts for review and analysis

✅ **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices

✅ **Dark Mode Support**: Comfortable viewing in any lighting condition

## 🤸 Quick Start

### Prerequisites

Ensure you have the following installed on your system:
- [Node.js](https://nodejs.org/en) (v18 or higher)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)
- [Git](https://git-scm.com/)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/akanksha718/PrepWise.git
   cd PrepWise
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables** (see [Environment Setup](#environment-setup) section)

4. **Run the development server**
   ```bash
   npm run dev
   ```

5. **Open in browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

## 🛠️ Environment Setup

Create a `.env.local` file in the project root with the following variables:

### Vapi Configuration
```env
NEXT_PUBLIC_VAPI_WEB_TOKEN=<your-vapi-web-token>
NEXT_PUBLIC_VAPI_ASSISTANT_ID=<your-vapi-assistant-id>
NEXT_PUBLIC_VAPI_WORKFLOW_ID=<your-vapi-workflow-id>
```

Get these from: https://dashboard.vapi.ai

### Google Gemini
```env
GOOGLE_GENERATIVE_AI_API_KEY=<your-google-gemini-api-key>
```

Get this from: https://ai.google.dev/

### Firebase Configuration
```env
NEXT_PUBLIC_FIREBASE_API_KEY=<your-firebase-api-key>
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=<your-firebase-auth-domain>
NEXT_PUBLIC_FIREBASE_PROJECT_ID=<your-firebase-project-id>
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=<your-firebase-storage-bucket>
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=<your-firebase-messaging-sender-id>
NEXT_PUBLIC_FIREBASE_APP_ID=<your-firebase-app-id>

# Server-side Firebase Admin
FIREBASE_PROJECT_ID=<your-firebase-project-id>
FIREBASE_CLIENT_EMAIL=<your-firebase-client-email>
FIREBASE_PRIVATE_KEY=<your-firebase-private-key>
```

Get these from: https://firebase.google.com/

### Other Configuration
```env
NEXT_PUBLIC_BASE_URL=http://localhost:3000
```

## 📁 Project Structure

```
ai_mock_interviews/
├── app/                          # Next.js app directory
│   ├── (auth)/                  # Authentication routes
│   │   ├── sign-in/
│   │   └── sign-up/
│   ├── (root)/                  # Main app routes
│   │   ├── interview/           # Interview pages
│   │   │   ├── [id]/           # Individual interview
│   │   │   └── feedback/       # Feedback page
│   │   └── page.tsx            # Dashboard
│   ├── api/                     # API routes
│   │   └── vapi/generate/      # Question generation endpoint
│   ├── layout.tsx
│   └── globals.css
├── components/                   # React components
│   ├── Agent.tsx                # Main interview interface
│   ├── AuthForm.tsx             # Auth form component
│   ├── InterviewCard.tsx        # Interview card component
│   └── ui/                      # shadcn/ui components
├── lib/                         # Utilities and actions
│   ├── actions/
│   │   ├── auth.action.ts       # Authentication logic
│   │   └── general.action.ts    # Database operations
│   ├── vapi.sdk.ts              # Vapi SDK initialization
│   └── utils.ts
├── firebase/                    # Firebase configuration
│   ├── admin.ts                 # Admin SDK setup
│   └── client.ts                # Client SDK setup
├── types/                       # TypeScript type definitions
│   ├── index.d.ts
│   └── vapi.d.ts
├── constants/                   # Constants and schemas
│   └── index.ts
├── public/                      # Static assets
├── firestore.indexes.json       # Firestore composite indexes
├── package.json
├── tsconfig.json
└── tailwind.config.ts
```

## 🔧 Recent Improvements

### Firestore Index Optimization
- Added composite indexes for efficient queries on `interviews` collection
- Implemented fallback mechanism for missing indexes with in-memory sorting
- Prevents "FAILED_PRECONDITION" errors during development

### Vapi SDK Compatibility
- Upgraded `@vapi-ai/web` to version 2.5.2
- Ensured compatibility with latest daily-js version
- Fixed assistant ID vs workflow ID configuration for web calls

### Error Handling & User Experience
- Added clear error messages for missing/invalid Vapi credentials
- Improved network error feedback with toast notifications
- Enhanced API error diagnostics for troubleshooting

## 🚀 Deployment

### Build for Production
```bash
npm run build
```

### Run Production Build Locally
```bash
npm run start
```

### Deploy to Vercel
1. Push your code to GitHub
2. Import repository on [Vercel](https://vercel.com)
3. Add environment variables in Vercel dashboard
4. Deploy automatically on push

### Deploy Firestore Indexes
```bash
firebase deploy --only firestore:indexes
```

## 📝 Key Configuration Notes

### Firestore Setup
- Ensure your Firebase project has Firestore database enabled
- Deploy composite indexes for optimal query performance (see `firestore.indexes.json`)

### Vapi Setup
- Create an assistant or squad in Vapi dashboard
- Use assistant ID (not workflow ID) for web calls
- Ensure your web token is active and has proper permissions

### Google Gemini
- Enable the Generative AI API in Google Cloud Console
- Ensure your API key has access to the `gemini-2.0-flash` model

## 🔐 Security Notes

- **Never commit `.env.local`** - add it to `.gitignore`
- Rotate credentials if they're accidentally exposed
- Use Firebase Security Rules to protect Firestore data
- Implement proper rate limiting for API endpoints

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📞 Support

For issues, questions, or suggestions:
- Open an issue on [GitHub](https://github.com/akanksha718/PrepWise/issues)
- Check existing documentation and FAQs

## 📄 License

This project is open source and available under the MIT License.

---

<p align="center">
  Built with ❤️ to help you ace your interviews
</p>
