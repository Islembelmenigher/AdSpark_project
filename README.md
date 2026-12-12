<div align="center">
  <br />
    <img src="public/readme/readme-hero.webp" alt="Project Banner">
  <br />

  <div>
<img src="https://img.shields.io/badge/-Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
<img src="https://img.shields.io/badge/-Cloudinary-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white" />
<img src="https://img.shields.io/badge/-Clerk-6C47FF?style=for-the-badge&logo=clerk&logoColor=white" />
<img src="https://img.shields.io/badge/-Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white" />
<img src="https://img.shields.io/badge/-Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />
<img src="https://img.shields.io/badge/-TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  </div>

  <h3 align="center">AdSpark | AI Ad Studio</h3>
</div>

## 📋 <a name="table">Table of Contents</a>

1. ✨ [Introduction](#introduction)
2. ⚙️ [Tech Stack](#tech-stack)
3. 🔋 [Features](#features)
4. 🤸 [Quick Start](#quick-start)

## <a name="introduction">✨ Introduction</a>

AdSpark is an AI ad studio that turns ordinary product photos into professional advertisements. Upload a product image, describe the ad you want, and get up to four different concepts back. Then refine them by chatting: change the background, adjust the lighting, remove unwanted objects and add a headline, with every edit saved as a new version.

Around the image workflow, the project covers accounts, teams, Free, Pro and Team plans with real checkout, and a credit system that never double charges, along with the system design decisions behind each part.

## <a name="tech-stack">⚙️ Tech Stack</a>

- **[Next.js](https://nextjs.org/)** is a React framework for building full-stack web applications with routing, server rendering and API endpoints in a single project. It powers the AdSpark interface and the server-side logic behind generation and credits.

- **[Cloudinary](https://cloudinary.com/)** is a media platform for storing, transforming, optimizing and delivering images at scale. In AdSpark it handles uploads, AI generation, every edit and resize, and fast delivery of the results.

- **[Clerk](https://clerk.com/)** is an authentication and user management platform with prebuilt UI components. In AdSpark it handles sign-in, teams where people invite each other, and subscription billing for the Free, Pro and Team plans.

- **[Prisma](https://www.prisma.io/)** is a TypeScript ORM that gives type-safe access to a database through a generated client. In AdSpark it connects to Prisma Postgres to store chats, images and credits, with a database that enforces your rules.

- **[Tailwind CSS](https://tailwindcss.com/)** is a utility-first CSS framework for styling interfaces directly in markup. It is used to style the AdSpark interface.

- **[TypeScript](https://www.typescriptlang.org/)** is a typed superset of JavaScript that catches errors at compile time. It types the whole AdSpark codebase.

## <a name="features">🔋 Features</a>

👉 **Product Photo to Ad**: Upload a product image, describe the ad you want, and generate it with AI.

👉 **Multiple Concepts**: Get up to four different ad concepts at once and pick the strongest one.

👉 **Chat-Based Editing**: Change backgrounds, adjust lighting, remove objects and add headlines by chatting.

👉 **Version History**: Every edit is saved as a new version, so you can always go back.

👉 **Resize and Download**: Resize your ads for any platform and download the final results.

👉 **Authentication**: Sign-in and accounts so every chat and image has an owner.

👉 **Teams**: Invite others to your organization and work in the same chats.

👉 **Plans and Checkout**: Free, Pro and Team plans with real subscription checkout.

👉 **Safe Credits**: A credit system that can't double charge on double clicks, retries or concurrent requests.

And many more, including code architecture and reusability.

## <a name="quick-start">🤸 Quick Start</a>

Follow these steps to set up the project locally on your machine.

**Prerequisites**

Make sure you have the following installed on your machine:

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/en)
- [npm](https://www.npmjs.com/) (Node Package Manager)

**Cloning the Repository**

```bash
git clone https://github.com/Islembelmenigher/AdSpark_project.git
cd AdSpark_project
```

**Installation**

Install the project dependencies using npm:

```bash
npm install
```

**Set Up Environment Variables**

Create a new file named `.env` in the root of your project and add the following content:

```env
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_SIGN_IN_FALLBACK_REDIRECT_URL=/
NEXT_PUBLIC_CLERK_SIGN_UP_FALLBACK_REDIRECT_URL=/

# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
NEXT_PUBLIC_CLERK_PRO_PLAN_ID=
NEXT_PUBLIC_CLERK_TEAM_PLAN_ID=

# Database
DATABASE_URL=
SEED_USER_ID=

# Cloudinary
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
CLOUDINARY_URL=
```

Replace the placeholder values with your real credentials. You can get these by signing up at: [**Cloudinary**](https://cloudinary.com/), [**Clerk**](https://clerk.com/) and [**Prisma**](https://www.prisma.io/).

**Running the Project**

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to view the project.
