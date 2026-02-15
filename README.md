# 🚀 Supportly AI – Full-Stack AI Customer Support SaaS Platform

Supportly AI is a production-ready, full-stack AI-powered customer support SaaS platform that enables businesses to automate customer interactions using real-time chat, voice AI, Convex Agents, and Retrieval-Augmented Generation (RAG).

This platform uses modern AI infrastructure and scalable architecture to deliver intelligent, context-aware, and automated customer support experiences.


---

# ✨ Features

💬 Real-time AI chat support  
🎙️ Voice AI support using VAPI  
🤖 Convex Agents for intelligent conversation orchestration  
🧠 Multi-model LLM integration (OpenAI, etc.)  
📚 Retrieval-Augmented Generation (RAG) knowledge system  
📄 Document ingestion and embeddings pipeline  
🎯 Context-aware AI responses  
🧑‍💼 Human escalation support  
🔐 Secure authentication using Clerk  
📊 Monitoring and error tracking using Sentry  
🎨 Modern UI with TailwindCSS and shadcn/ui  
⚡ Scalable monorepo architecture using Turborepo  

---

# 🛠️ Tech Stack

## Frontend
• Next.js 15  
• React  
• TailwindCSS  
• shadcn/ui  

## Backend
• Convex (real-time backend and database)

## AI / ML
• OpenAI API / LLMs  
• Convex Agents  
• Retrieval-Augmented Generation (RAG)  
• Embeddings and vector retrieval  

## Infrastructure
• AWS  
• Vercel (Deployment)  
• Clerk (Authentication)  
• Sentry (Monitoring)

## Monorepo
• Turborepo  
• pnpm workspaces  

---

# 🧩 Architecture

Supportly AI uses a modern AI SaaS architecture:

• Convex handles backend logic and real-time database  
• LLM processes and generates intelligent responses  
• RAG retrieves relevant knowledge from stored documents  
• Convex Agents manage conversations and tool calling  
• Clerk manages authentication  
• VAPI enables voice AI communication  

---

# 📁 Folder Structure

supportly-ai/

├── apps/
│ └── web/ # Next.js frontend app

├── packages/
│ └── ui/ # Shared UI components

├── convex/ # Backend logic and database

├── components/ # Reusable components

├── lib/ # Utility functions

├── public/ # Static assets

├── package.json

└── README.md


---

# ⚡ Getting Started

## 1️⃣ Clone the Repository

git clone https://github.com/yourusername/supportly-ai.git


---

## 2️⃣ Navigate to project folder

cd supportly-ai


---

## 3️⃣ Install dependencies

Make sure you have installed:

• Node.js  
• pnpm  

Then run:

pnpm install


---

## 4️⃣ Setup Environment Variables

Create file:

.env.local


Add:

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=

OPENAI_API_KEY=

CONVEX_DEPLOYMENT=

VAPI_API_KEY=

SENTRY_DSN=


---

## 5️⃣ Run Development Server

pnpm dev


App will run on:

http://localhost:3000


---

# 🚀 Deployment

You can deploy easily using:

• Vercel  
• AWS  

Recommended:

Vercel deployment for frontend  
Convex deployment for backend  

---

# 🌟 Key Highlights

✅ Production-ready SaaS platform  
✅ Full-stack AI architecture  
✅ Real-time chat and voice AI  
✅ RAG-based knowledge system  
✅ Convex Agents integration  
✅ Scalable monorepo structure  
✅ Modern developer experience  

---

# 📄 Resume Project Reference

Supportly – AI Customer Support SaaS Platform  
Nov 2025 – Feb 2026  

• Built full-stack B2B SaaS platform using Next.js, Convex, and LLMs  
• Implemented RAG-based knowledge retrieval system  
• Integrated real-time chat and voice AI  
• Designed scalable production-level system  

---

# 👨‍💻 Author

Your Name : SHREYANK PANDEY 

GitHub: https://github.com/ShreyankP18  

LinkedIn: https://linkedin.com/in/shreyankp18  

---

# 📜 License

This project is for portfolio and educational purposes.

---

# ⭐ Support

If you found this project useful, please consider giving it a star ⭐
