# 🍳 AI-RECIPE — Your Intelligent AI Cooking Companion

<div align="center">

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=700&size=27&duration=3000&pause=1000&color=22C55E&center=true&vCenter=true&width=650&lines=Discover+Recipes+with+AI+%F0%9F%A4%96;Turn+Ingredients+into+Delicious+Meals+%F0%9F%8D%B3;Your+Smart+Kitchen+Starts+Here+%F0%9F%94%A5" alt="Animated typing introduction" />

**Discover. Create. Cook. Enjoy.**

An AI-powered recipe platform designed to make cooking smarter, easier, and more enjoyable.

<br/>

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-Visit_AI--RECIPE-16a34a?style=for-the-badge)](https://davecookai.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-Source_Code-181717?style=for-the-badge&logo=github)](https://github.com/daveontrack/AI-RECIPE)
[![Next.js](https://img.shields.io/badge/Next.js-16-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react)](https://react.dev/)

</div>

---

## ✨ Overview

AI-RECIPE is a full-stack AI-powered recipe platform that brings artificial intelligence into the cooking experience.

Built with modern web technologies, it combines AI integration, user authentication, database services, and a responsive user interface to create an intelligent cooking companion.

Whether you're exploring new meals or looking for inspiration in the kitchen, AI-RECIPE aims to make recipe discovery and creation more accessible.

## 🚀 Key Features

- 🤖 **AI-Powered Recipe Experience** — Integrates Google's Generative AI.
- 🍽️ **Smart Cooking Platform** — A modern platform centered around recipe discovery and creation.
- 🔐 **Secure Authentication** — User authentication powered by Clerk.
- 🗄️ **Database Integration** — Supabase-powered data management.
- ⚡ **Real-Time Capabilities** — Supabase Realtime integration.
- 💳 **Billing Integration** — Clerk billing dependencies.
- 🛡️ **Application Protection** — Arcjet integration.
- 📄 **PDF Generation** — React PDF integration.
- 🎨 **Modern UI** — Built with Tailwind CSS and Radix UI.
- 📱 **Responsive Experience** — Designed for modern web experiences.

## 🛠️ Technology Stack

<div align="center">

| Category | Technologies |
|---|---|
| Frontend | Next.js 16, React 19 |
| Styling | Tailwind CSS 4 |
| UI Components | Radix UI, Lucide React |
| AI Integration | Google Generative AI |
| Authentication | Clerk |
| Database | Supabase |
| Security | Arcjet |
| PDF | React PDF |
| Deployment | Vercel |

</div>

## 🏗️ Architecture

```mermaid
flowchart TD
    A["👤 User"] --> B["🌐 Next.js Application"]
    B --> C["⚛️ React UI"]
    B --> D["🔐 Clerk Authentication"]
    B --> E["🤖 Google Generative AI"]
    B --> F["🗄️ Supabase"]
    B --> G["🛡️ Arcjet Security"]
    F --> H["📡 Realtime Services"]
    B --> I["📄 PDF Generation"]
```

## 📸 Screenshots

<div align="center">

<!-- Add your actual project screenshots here -->

| Application Interface | Recipe Experience |
|---|---|
| Add your homepage screenshot | Add your recipe screenshot |

</div>

**Live Preview:** https://davecookai.vercel.app/

## ⚙️ Getting Started

Follow these instructions to run AI-RECIPE locally.

### 1. Clone the repository

```bash
git clone https://github.com/daveontrack/AI-RECIPE.git
```

### 2. Navigate to the frontend

```bash
cd AI-RECIPE/frontend
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env.local` file inside the `frontend` directory.

Add the environment variables required by your project:

```env
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=

# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=

# Google Generative AI
GOOGLE_GENERATIVE_AI_API_KEY=

# Arcjet
ARCJET_KEY=
```

Use the exact variable names referenced in your source code and initialization files. Do not commit your real API keys.

### 5. Run the development server

```bash
npm run dev
```

### 6. Open your browser

```text
http://localhost:3000
```

## 📁 Project Structure

```text
AI-RECIPE/
│
├── frontend/
│   ├── app/
│   ├── components/
│   ├── lib/
│   ├── public/
│   ├── package.json
│   └── ...
│
├── supabase/
│   └── ...
│
├── .gitignore
└── README.md
```

*The structure above is a high-level overview; consult the repository for the complete directory structure.*

## 🌍 Live Application

Experience AI-RECIPE online:

<div align="center">

### 🍳 Ready to explore smarter cooking?

[![Explore AI-RECIPE](https://img.shields.io/badge/EXPLORE_AI--RECIPE-16a34a?style=for-the-badge&logo=vercel&logoColor=white)](https://davecookai.vercel.app/)

**https://davecookai.vercel.app/**

</div>

## 🔒 Security

- Environment variables are used for application configuration.
- Clerk provides authentication services.
- Arcjet provides application protection.
- Supabase provides backend data services.

Never expose private API keys, database credentials, or authentication secrets in your repository.

## 🤝 Contributing

Contributions, suggestions, and feedback are welcome!

1. Fork this repository.
2. Create a feature branch.
3. Make your changes.
4. Commit your changes.
5. Submit a pull request.

## 👨‍💻 Developer

**Dawit Mengesha Beriso**

Full-Stack Software Developer | AI & Web Application Developer

- GitHub: [@daveontrack](https://github.com/daveontrack)
- Portfolio: [dawitmengesha.netlify.app](https://dawitmengesha.netlify.app/)
- Project: [AI-RECIPE](https://github.com/daveontrack/AI-RECIPE)

---

<div align="center">

### ⭐ If you like AI-RECIPE, consider giving it a star!

**Built with ❤️, creativity, and AI.**

<img src="https://img.shields.io/badge/Made_with-Next.js-black?style=flat-square&logo=next.js" />
<img src="https://img.shields.io/badge/Powered_by-AI-16a34a?style=flat-square" />

</div>
