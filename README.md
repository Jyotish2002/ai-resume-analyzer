# AI Resume Analyzer

An intelligent resume analysis tool that provides ATS scoring, personalized feedback, and actionable suggestions to help job seekers optimize their resumes for specific positions.

![AI Resume Analyzer](public/images/bg-main.svg)

## ✨ Features

- **🔐 Secure Authentication** - User authentication powered by Puter.js
- **📄 Resume Upload & Storage** - Upload and securely store multiple resumes
- **🤖 AI-Powered Analysis** - Get intelligent feedback using GPT/Claude AI models
- **📊 ATS Score** - Receive an Applicant Tracking System compatibility score
- **💡 Smart Suggestions** - Get personalized improvement tips and recommendations
- **📱 Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- **☁️ Cloud Storage** - All your resumes stored safely in the cloud

## 🛠️ Tech Stack

- **React 19** - Modern React with hooks
- **React Router v7** - Advanced routing with data loading
- **TypeScript** - Type-safe code
- **Tailwind CSS** - Utility-first styling
- **Vite** - Fast build tool and dev server
- **Puter.js** - Serverless auth, storage, and AI
- **Zustand** - Lightweight state management
- **PDF.js** - PDF rendering and conversion

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)

### Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd ai-resume-analyzer
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to:
```
http://localhost:5173
```

## 📝 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm start` - Run production build
- `npm run typecheck` - Type check TypeScript files

## 🎯 How It Works

1. **Sign In** - Authenticate using Puter's secure auth system
2. **Upload Resume** - Drop your PDF resume file
3. **Provide Job Details** - Enter company name, job title, and job description
4. **Get Analysis** - AI analyzes your resume against the job requirements
5. **Review Feedback** - See your ATS score and improvement suggestions

## 📂 Project Structure

```
ai-resume-analyzer/
├── app/
│   ├── components/     # Reusable UI components
│   ├── lib/           # Utility functions and stores
│   ├── routes/        # Page routes
│   └── root.tsx       # Root layout
├── constants/         # App constants
├── public/           # Static assets
├── types/            # TypeScript type definitions
└── package.json      # Project dependencies
```

## 🔒 Privacy & Security

- User authentication is handled securely through Puter.js
- Resumes are stored in your personal Puter cloud storage
- AI processing is done through Puter's secure API
- No data is stored on external servers

## 🤝 Contributing

Contributions are welcome! Feel free to:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Jyotish Yadav**

## 🙏 Acknowledgments

- Built with [Puter.js](https://puter.com) for serverless backend
- AI analysis powered by GPT/Claude
- PDF processing with [PDF.js](https://mozilla.github.io/pdf.js/)

---

Made with ❤️ by Jyotish
