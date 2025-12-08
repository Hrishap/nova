# Nova - AI Mock Interview Platform

## Overview

Nova is an AI-powered mock interview platform that helps users improve their interview skills through personalized practice sessions. Using advanced AI technology, Nova generates realistic interview questions, records responses, and provides detailed feedback to help users ace their job interviews.

## Features

### 🏠 Public Features
- **Landing Page**: Professional homepage showcasing platform capabilities
- **Statistics Dashboard**: Display of user success metrics (250k+ offers received, 1.2M+ interviews aced)
- **Technology Showcase**: Integration with popular platforms (Firebase, Google Meet, Zoom, Microsoft Teams)

### 🔐 Authentication
- **Clerk Integration**: Secure user authentication and management
- **Sign Up/Sign In**: Seamless user registration and login process

### 🎯 Core Interview Features
- **Custom Interview Creation**: Create mock interviews based on:
  - Job position
  - Years of experience
  - Technology stack
  - Custom description
- **AI-Powered Question Generation**: Automatically generate relevant interview questions using Google Generative AI
- **Real-time Recording**: Webcam and microphone integration for authentic interview simulation
- **Speech-to-Text**: Convert spoken answers to text for analysis
- **Live Feedback**: Instant AI-generated feedback on responses

### 📊 Dashboard & Analytics
- **Interview Management**: View and manage all created mock interviews
- **Progress Tracking**: Monitor interview history and performance
- **Interactive Cards**: Visual representation of each interview session

### 📈 Feedback System
- **Comprehensive Analysis**: Detailed breakdown of each answer including:
  - Expected answer
  - User's response
  - AI-generated feedback
  - Rating out of 10
- **Overall Performance**: Aggregate rating across all questions
- **Improvement Suggestions**: Actionable advice for better performance

## Tech Stack

### Frontend
- **React 18**: Modern React with hooks and functional components
- **TypeScript**: Type-safe development
- **Vite**: Fast build tool and development server
- **TailwindCSS**: Utility-first CSS framework
- **Radix UI**: Accessible component library

### Backend & Database
- **Firebase Firestore**: NoSQL database for storing interviews and user data
- **Firebase Storage**: File storage capabilities

### Authentication
- **Clerk**: Complete authentication solution

### AI & ML
- **Google Generative AI**: For question generation and feedback analysis
- **Speech Recognition**: Browser-based speech-to-text capabilities

### Additional Libraries
- **React Router**: Client-side routing
- **React Hook Form**: Form management with validation
- **Zod**: Schema validation
- **React Webcam**: Camera integration
- **Sonner**: Toast notifications
- **Lucide React**: Icon library
- **React Fast Marquee**: Animated marquee component

## Project Structure

```
nova/
├── public/
│   ├── assets/
│   │   ├── img/
│   │   └── svg/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── ui/          # Reusable UI components
│   │   └── ...          # Feature-specific components
│   ├── config/          # Configuration files
│   ├── handlers/        # Authentication handlers
│   ├── layouts/         # Page layouts
│   ├── lib/             # Utility functions
│   ├── provider/        # Context providers
│   ├── routes/          # Page components
│   ├── scripts/         # Utility scripts
│   ├── types/           # TypeScript type definitions
│   ├── App.tsx          # Main app component
│   ├── main.tsx         # App entry point
│   └── vite-env.d.ts    # Vite environment types
├── .env.local           # Environment variables (gitignored)
├── package.json
├── tsconfig.json
├── vite.config.ts
└── tailwind.config.js
```

## Installation

### Prerequisites
- Node.js (v18 or higher)
- pnpm package manager
- Git

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/Hrishap/nova.git
   cd nova
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Configuration**

   Create a `.env.local` file in the root directory and add the following environment variables:

   ```env
   # Clerk Authentication
   VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key

   # Firebase Configuration
   VITE_FIREBASE_API_KEY=your_firebase_api_key
   VITE_FIREBASE_AUTH_DOMAIN=your_firebase_auth_domain
   VITE_FIREBASE_PROJECT_ID=your_firebase_project_id
   VITE_FIREBASE_STORAGE_BUCKET=your_firebase_storage_bucket
   VITE_FIREBASE_MESSAGING_SENDER_ID=your_firebase_messaging_sender_id
   VITE_FIREBASE_APP_ID=your_firebase_app_id

   # Google AI
   VITE_GOOGLE_AI_API_KEY=your_google_ai_api_key
   ```

4. **Firebase Setup**
   - Create a new Firebase project at [Firebase Console](https://console.firebase.google.com/)
   - Enable Firestore Database
   - Configure Authentication with Clerk
   - Add your Firebase config to environment variables

5. **Clerk Setup**
   - Create a Clerk application at [Clerk Dashboard](https://dashboard.clerk.com/)
   - Configure authentication providers
   - Add publishable key to environment variables

6. **Google AI Setup**
   - Get API key from [Google AI Studio](https://makersuite.google.com/app/apikey)
   - Add API key to environment variables

## Usage

### Development
```bash
npm run dev
```

### Build for Production
```bash
npm run build
```

### Preview Production Build
```bash
npm run preview
```

### Linting
```bash
npm run lint
```

## Application Flow

1. **User Registration/Login**: Users sign up or log in using Clerk authentication
2. **Dashboard Access**: Authenticated users access their personal dashboard
3. **Interview Creation**: Users create custom mock interviews by specifying:
   - Job position
   - Experience level
   - Technology stack
   - Additional requirements
4. **Question Generation**: AI generates relevant interview questions based on input
5. **Mock Interview**: Users participate in video-recorded mock interviews
6. **Real-time Feedback**: AI analyzes responses and provides immediate feedback
7. **Detailed Analysis**: Post-interview, users receive comprehensive feedback with ratings

## Data Models

### Interview
```typescript
interface Interview {
  id: string;
  position: string;
  description: string;
  experience: number;
  userId: string;
  techStack: string;
  questions: { question: string; answer: string }[];
  createdAt: Timestamp;
  updateAt: Timestamp;
}
```

### User Answer
```typescript
interface UserAnswer {
  id: string;
  mockIdRef: string;
  question: string;
  correct_ans: string;
  user_ans: string;
  feedback: string;
  rating: number;
  userId: string;
  createdAt: Timestamp;
  updateAt: Timestamp;
}
```

## API Integrations

- **Clerk Auth**: User authentication and session management
- **Firebase Firestore**: Real-time database for interviews and responses
- **Google Generative AI**: AI-powered question generation and feedback analysis

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Code Quality

- **ESLint**: Code linting and formatting
- **TypeScript**: Type checking
- **Prettier**: Code formatting (via ESLint)

## Deployment

The application is built with Vite and can be deployed to any static hosting service:

- Vercel
- Netlify
- Firebase Hosting
- AWS S3 + CloudFront

## Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge

## Performance

- **Vite**: Fast development and optimized production builds
- **Code Splitting**: Automatic route-based code splitting
- **Lazy Loading**: Components loaded on demand

## Security

- **Clerk Authentication**: Secure user authentication
- **Environment Variables**: Sensitive data stored securely
- **Firebase Security Rules**: Database access control
- **HTTPS Only**: Secure communication

## Future Enhancements

- [ ] Mobile application (React Native)
- [ ] Advanced analytics dashboard
- [ ] Interview recording storage and playback
- [ ] Collaborative mock interviews
- [ ] Integration with job platforms (LinkedIn, Indeed)
- [ ] Multi-language support
- [ ] Voice analysis for tone and confidence assessment

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- **Google AI** for generative AI capabilities
- **Clerk** for authentication infrastructure
- **Firebase** for backend services
- **Vercel** for hosting and deployment
- **Open source community** for amazing libraries and tools

---

**Built with using React, TypeScript, and AI**
