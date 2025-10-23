# 🚀 Hire Orbit

<div align="center">
  <h3>An Innovative Job Portal Platform</h3>
  <p>Launch Your Career into Orbit - Connecting Top Talent with Leading Companies</p>
</div>

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Project Structure](#project-structure)
- [Key Features Breakdown](#key-features-breakdown)
- [API Routes & Actions](#api-routes--actions)
- [Database Models](#database-models)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)

---

## 🌟 Overview

**Hire Orbit** is a modern, full-stack job portal application built with Next.js 14, designed to bridge the gap between talented candidates and forward-thinking recruiters. The platform offers a seamless experience for job seekers to find their dream roles and for companies to discover exceptional talent.

### Why Hire Orbit?

- **Dual User Experience**: Separate, optimized workflows for candidates and recruiters
- **AI-Powered Resume Analysis**: Leverage Google Gemini AI to analyze resumes against job descriptions
- **Premium Membership Plans**: Monetization through Stripe-powered subscription tiers
- **Social Feed**: Community engagement through tech-related posts and discussions
- **Real-time Application Tracking**: Monitor application status from submission to decision
- **Modern UI/UX**: Beautiful, responsive design with dark mode support

---

## ✨ Features

### 🔐 Authentication & Authorization
- Secure authentication powered by **Clerk**
- Role-based access control (Candidate/Recruiter)
- Protected routes with middleware
- Seamless sign-in/sign-up experience

### 🎨 User Interface
- **Dark Mode & Light Mode** toggle
- Fully **responsive design** for desktop, tablet, and mobile
- Modern UI components using **shadcn/ui** and **Radix UI**
- Smooth animations with **Framer Motion**
- Beautiful typing animations and icon clouds

### 👤 Candidate Features

#### Profile Management
- Comprehensive profile creation with personal and professional details
- Resume upload and management (PDF support)
- Skills, experience, and education tracking
- LinkedIn and GitHub profile integration

#### Job Search & Application
- Browse jobs from top global and Indian companies
- Advanced filtering by location, type, experience level
- One-click job applications
- Application history tracking

#### Activity Dashboard
- Track all submitted applications
- View application status (Pending/Selected/Rejected)
- Monitor recruiter responses in real-time

#### AI Resume Analyzer
- Upload resume and job description
- Get ATS (Applicant Tracking System) score
- Identify missing keywords
- Receive personalized improvement suggestions
- Powered by **Google Gemini AI**

#### Membership Plans
- Free tier with limited applications
- Premium plans for unlimited job applications
- Annual subscription model

### 🏢 Recruiter Features

#### Company Profile
- Create and manage company profiles
- Update company information and branding
- Showcase company culture

#### Job Posting
- Post job openings with detailed descriptions
- Specify requirements, skills, and experience levels
- Set job type (Full-time, Part-time, Contract, Remote)
- Manage multiple job listings

#### Candidate Management
- View all applicants for each job posting
- Access candidate profiles and resumes
- Review candidate qualifications and experience
- Make hiring decisions (Select/Reject)

#### Membership Plans
- Free tier with limited job postings
- Premium plans for unlimited job postings
- Subscription-based pricing

### 📱 Community Features

#### Social Feed
- Share tech-related posts with the community
- Include headings, content, and images
- Like and engage with posts
- View posts from all Hire Orbit users
- Timestamp tracking for all posts

### 💳 Payment Integration
- Secure payment processing via **Stripe**
- Subscription management
- Multiple pricing tiers
- Automatic membership activation

### 📊 Analytics
- **Vercel Analytics** integration
- Track user engagement and platform usage
- Monitor application success rates

---

## 🛠️ Tech Stack

### Frontend
- **Framework**: [Next.js 14](https://nextjs.org/) (App Router)
- **Language**: JavaScript (JSX)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **UI Components**: 
  - [shadcn/ui](https://ui.shadcn.com/)
  - [Radix UI](https://www.radix-ui.com/)
- **Animations**: [Framer Motion](https://www.framer.com/motion/)
- **Icons**: [Lucide React](https://lucide.dev/)
- **Theme**: [next-themes](https://github.com/pacocoursey/next-themes)

### Backend
- **Runtime**: Next.js Server Actions
- **Database**: [MongoDB](https://www.mongodb.com/) with [Mongoose](https://mongoosejs.com/)
- **Authentication**: [Clerk](https://clerk.com/)
- **File Storage**: [Supabase](https://supabase.com/)
- **Payment**: [Stripe](https://stripe.com/)
- **AI**: [Google Generative AI (Gemini)](https://ai.google.dev/)

### DevOps & Tools
- **Deployment**: [Vercel](https://vercel.com/)
- **Analytics**: Vercel Analytics
- **Version Control**: Git
- **Package Manager**: npm

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ installed
- MongoDB database (local or cloud)
- Clerk account for authentication
- Stripe account for payments
- Supabase account for file storage
- Google AI API key for resume analysis

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/hire-orbit.git
   cd hire-orbit
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   
   Create a `.env.local` file in the root directory and add the following variables:
   ```env
   # MongoDB
   MONGODB_URL=your_mongodb_connection_string

   # Clerk Authentication
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
   CLERK_SECRET_KEY=your_clerk_secret_key
   NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
   NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
   NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/onboard
   NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/onboard

   # Stripe Payment
   NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=your_stripe_publishable_key
   STRIPE_SECRET_KEY=your_stripe_secret_key

   # Supabase Storage
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key

   # Google Gemini AI
   GOOGLE_GEMINI_API_KEY=your_google_gemini_api_key

   # Application URL
   URL=http://localhost:3000
   ```

4. **Run the development server**
   ```bash
   npm run dev
   ```

5. **Open your browser**
   
   Navigate to [http://localhost:3000](http://localhost:3000)

### Build for Production

```bash
npm run build
npm start
```

---

## 🔐 Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `MONGODB_URL` | MongoDB connection string | ✅ |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk publishable key | ✅ |
| `CLERK_SECRET_KEY` | Clerk secret key | ✅ |
| `NEXT_PUBLIC_CLERK_SIGN_IN_URL` | Sign-in page URL | ✅ |
| `NEXT_PUBLIC_CLERK_SIGN_UP_URL` | Sign-up page URL | ✅ |
| `NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL` | Redirect after sign-in | ✅ |
| `NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL` | Redirect after sign-up | ✅ |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | Stripe publishable key | ✅ |
| `STRIPE_SECRET_KEY` | Stripe secret key | ✅ |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL | ✅ |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anonymous key | ✅ |
| `GOOGLE_GEMINI_API_KEY` | Google Gemini API key | ✅ |
| `URL` | Application base URL | ✅ |

---

## 📁 Project Structure

```
hire-orbit/
├── src/
│   ├── actions/
│   │   └── index.js              # Server actions for CRUD operations
│   ├── app/
│   │   ├── account/              # Account management page
│   │   ├── activity/             # Candidate activity tracking
│   │   ├── analyzer/             # AI resume analyzer
│   │   ├── companies/            # Companies listing
│   │   ├── feed/                 # Social feed
│   │   ├── jobs/                 # Job listings
│   │   ├── membership/           # Membership plans
│   │   ├── onboard/              # User onboarding
│   │   ├── sign-in/              # Sign-in page
│   │   ├── sign-up/              # Sign-up page
│   │   ├── layout.js             # Root layout
│   │   ├── page.js               # Homepage
│   │   └── globals.css           # Global styles
│   ├── components/
│   │   ├── account-info/         # Account information component
│   │   ├── analyzeResume/        # Resume analyzer component
│   │   ├── candidate-activity/   # Activity dashboard
│   │   ├── candidate-job-card/   # Job card for candidates
│   │   ├── candidate-list/       # List of candidates
│   │   ├── common-card/          # Reusable card component
│   │   ├── common-form/          # Reusable form component
│   │   ├── common-layout/        # Common layout wrapper
│   │   ├── companies/            # Companies component
│   │   ├── feed/                 # Feed component
│   │   ├── homepage-button-controls/ # Homepage buttons
│   │   ├── job-applicants/       # Job applicants list
│   │   ├── job-listing/          # Job listing component
│   │   ├── magicui/              # Magic UI components
│   │   ├── membership/           # Membership component
│   │   ├── on-board/             # Onboarding component
│   │   ├── post-new-job/         # Job posting form
│   │   ├── recruiter-job-card/   # Job card for recruiters
│   │   └── ui/                   # shadcn/ui components
│   ├── database/
│   │   └── index.js              # MongoDB connection
│   ├── models/
│   │   ├── application.js        # Application model
│   │   ├── job.js                # Job model
│   │   ├── post.js               # Post model
│   │   └── profile.js            # Profile model
│   ├── lib/
│   │   └── utils.js              # Utility functions
│   ├── utils/                    # Additional utilities
│   └── middleware.js             # Route protection middleware
├── public/                       # Static assets
├── .gitignore
├── components.json               # shadcn/ui configuration
├── jsconfig.json                 # JavaScript configuration
├── next.config.mjs               # Next.js configuration
├── package.json                  # Dependencies
├── postcss.config.mjs            # PostCSS configuration
├── tailwind.config.js            # Tailwind CSS configuration
└── README.md                     # This file
```

---

## 🔑 Key Features Breakdown

### 1. AI-Powered Resume Analysis

The resume analyzer uses Google's Gemini AI to provide:
- **ATS Score**: Compatibility score with job requirements
- **Missing Keywords**: Identifies keywords from job description not in resume
- **Improvement Suggestions**: Actionable recommendations to enhance resume

**Location**: `/analyzer`

### 2. Membership System

Three-tier subscription model:
- **Free Tier**: Limited applications/postings
- **Premium Tier**: Unlimited access with additional features
- **Enterprise Tier**: Custom solutions for large organizations

Payment processing handled securely through Stripe with automatic subscription management.

### 3. Application Tracking System

Real-time status updates:
- **Applied**: Initial application submission
- **Under Review**: Recruiter is reviewing
- **Selected**: Moved to next round
- **Rejected**: Application declined

### 4. Social Feed

Community engagement platform:
- Share industry insights
- Post tech-related content
- Engage with other users
- Build professional network

---

## 🔄 API Routes & Actions

### Server Actions (src/actions/index.js)

#### Profile Management
- `createProfileAction(formData, pathToRevalidate)` - Create user profile
- `fetchProfileAction(id)` - Fetch profile by user ID
- `updateProfileAction(data, pathToRevalidate)` - Update profile information
- `getCandidateDetailsByIDAction(currentCandidateID)` - Get candidate details

#### Job Management
- `postNewJobAction(formData, pathToRevalidate)` - Create new job posting
- `fetchJobsForRecruiterAction(id)` - Fetch jobs posted by recruiter
- `fetchJobsForCandidateAction(filterParams)` - Fetch jobs with filters
- `createFilterCategoryAction()` - Get filter categories

#### Application Management
- `createJobApplicationAction(data, pathToRevalidate)` - Submit job application
- `fetchJobApplicationsForCandidate(candidateID)` - Get candidate's applications
- `fetchJobApplicationsForRecruiter(recruiterID)` - Get recruiter's applications
- `updateJobApplicationAction(data, pathToRevalidate)` - Update application status

#### Payment & Membership
- `createPriceIdAction(data)` - Create Stripe price ID
- `createStripePaymentAction(data)` - Process Stripe payment

#### Social Feed
- `createFeedPostAction(data, pathToRevalidate)` - Create new post
- `fetchAllFeedPostsAction()` - Fetch all posts
- `updateFeedPostAction(data, pathToRevalidate)` - Update post (likes)
- `deleteFeedPostAction(id)` - Delete post

---

## 🗄️ Database Models

### Profile Model
```javascript
{
  userId: String,
  role: String, // "candidate" or "recruiter"
  email: String,
  isPremiumUser: Boolean,
  memberShipType: String,
  memberShipStartDate: String,
  memberShipEndDate: String,
  recrutierInfo: {
    name: String,
    companyName: String,
    companyRole: String
  },
  candidateInfo: {
    name: String,
    currentJobLocation: String,
    preferedJobLocation: String,
    currentSalary: String,
    noticePeriod: String,
    skills: String,
    currentCompany: String,
    previousCompany: String,
    totalExperience: String,
    college: String,
    collegeLocation: String,
    graduatedYear: String,
    linkedinProfile: String,
    githubProfile: String,
    resume: String
  }
}
```

### Job Model
```javascript
{
  companyName: String,
  title: String,
  location: String,
  type: String, // "Full-time", "Part-time", "Contract", "Remote"
  experience: String,
  description: String,
  skills: String,
  recruiterId: String,
  applicants: [{
    name: String,
    email: String,
    userId: String,
    status: String // "Applied", "Selected", "Rejected"
  }]
}
```

### Application Model
```javascript
{
  recruiterUserID: String,
  name: String,
  email: String,
  candidateUserID: String,
  status: Array,
  jobID: String,
  jobAppliedDate: String
}
```

### Post Model
```javascript
{
  userId: String,
  userName: String,
  heading: String,
  content: String,
  image: String,
  likes: [{
    reactorUserId: String,
    reactorUserName: String
  }],
  createdAt: Date
}
```

---

## 🚢 Deployment

### Deploy to Vercel (Recommended)

1. **Push your code to GitHub**

2. **Import project to Vercel**
   - Go to [Vercel](https://vercel.com)
   - Click "New Project"
   - Import your GitHub repository

3. **Configure environment variables**
   - Add all environment variables from `.env.local`
   - Ensure all API keys are correctly set

4. **Deploy**
   - Vercel will automatically build and deploy
   - Your app will be live at `your-project.vercel.app`

### Deploy to Other Platforms

The application can be deployed to any platform that supports Next.js:
- **Netlify**
- **Railway**
- **AWS Amplify**
- **Digital Ocean**

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Guidelines

- Follow the existing code style
- Write meaningful commit messages
- Test your changes thoroughly
- Update documentation as needed

---

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 🙏 Acknowledgments

- [Next.js](https://nextjs.org/) - The React Framework
- [Clerk](https://clerk.com/) - Authentication & User Management
- [Stripe](https://stripe.com/) - Payment Processing
- [MongoDB](https://www.mongodb.com/) - Database
- [Supabase](https://supabase.com/) - File Storage
- [Google AI](https://ai.google.dev/) - AI-Powered Features
- [shadcn/ui](https://ui.shadcn.com/) - UI Components
- [Vercel](https://vercel.com/) - Hosting & Analytics

---

## 📧 Contact & Support

For questions, issues, or suggestions:
- Open an issue on GitHub
- Contact the development team

---

<div align="center">
  <p>Made with ❤️ by the Hire Orbit Team</p>
  <p>⭐ Star this repo if you find it helpful!</p>
</div>
