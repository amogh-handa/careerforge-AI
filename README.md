# CareerForge AI - Your Intelligent Career Development Platform 🚀

Built with ❤️ by Amogh Handa

## Overview

CareerForge AI is a comprehensive career development platform that leverages artificial intelligence to help professionals create compelling resumes, generate tailored cover letters, and prepare for interviews. The platform provides personalized guidance based on your industry, experience, and skills.

## Key Features

### 🎯 Smart Resume Builder
- Interactive Markdown editor for creating professional resumes
- AI-powered content suggestions and improvements
- Real-time preview and PDF export functionality
- Industry-specific templates and formatting

### ✍️ AI Cover Letter Generator
- Customized cover letters based on job descriptions
- Company and role-specific content generation
- Professional formatting and tone
- Easy management and editing of multiple versions

### 🎓 Interview Preparation
- Industry-specific practice questions
- Performance tracking and analytics
- Real-time feedback and suggestions
- Progress monitoring with detailed statistics

## Technology Stack

- **Frontend**: Next.js 14, TailwindCSS, Shadcn UI
- **Backend**: Next.js Server Actions, Prisma ORM
- **Database**: Neon (Serverless Postgres)
- **Authentication**: Clerk
- **AI Integration**: Google Gemini 1.5
- **Job Processing**: Inngest

## Getting Started

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file with the following variables:
   ```
   DATABASE_URL=
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
   CLERK_SECRET_KEY=
   NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
   NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
   NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/onboarding
   NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/onboarding
   GEMINI_API_KEY=
   ```
4. Run the development server:
   ```bash
   npm run dev
   ```

## Contributing

Feel free to contribute to this project by creating issues or submitting pull requests. All contributions are welcome!

## License

This project is licensed under the MIT License.

---

Made with 💪 by [Amogh Handa](https://github.com/amoghhanda)
