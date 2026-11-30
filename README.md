<div align="center">

  <!-- Animated Dark Mode Hero Wave Banner -->
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:090D16,35:0E78F9,70:38BDF8,100:090D16&height=240&section=header&text=YOOM&fontSize=85&fontColor=FFFFFF&animation=twinkling&fontAlignY=36&desc=Next-Gen%20Real-Time%20Video%20Conferencing%20Platform&descAlignY=58&descSize=20" width="100%" alt="YOOM Animated Banner" />

  <br /><br />

  <!-- Primary Animated Typing SVG -->
  <a href="https://github.com/codewithadish/yoom">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=800&size=24&duration=2600&pause=900&color=38BDF8&center=true&vCenter=true&width=720&height=48&lines=%E2%9A%A1+Ultra-Low+Latency+HD+Video+%26+Audio+Calls;%F0%9F%94%90+Secure+Authentication+Powered+by+Clerk;%F0%9F%8C%99+Sleek+Dark+Mode+Interface+%26+Controls;%F0%9F%93%B9+Instant+Meetings+%E2%80%A2+Scheduling+%E2%80%A2+Recordings;%F0%9F%9A%80+Built+with+Next.js+14%2C+TypeScript+%26+Stream+SDK" alt="YOOM Animated Features" />
  </a>

  <br /><br />

  <!-- Secondary Status Typing SVG -->
  <img src="https://readme-typing-svg.demolab.com?font=Plus+Jakarta+Sans&weight=500&size=15&duration=3200&pause=1200&color=94A3B8&center=true&vCenter=true&width=640&height=30&lines=Beginner-Friendly+Setup+Guide+%E2%80%A2+Dark+Mode+UI;Install%2C+Configure+.env.local%2C+Run+%26+Deploy+on+Netlify" alt="YOOM Status" />

  <br /><br />

  <!-- High-Quality Tech Stack Badges -->
  <p align="center">
    <img src="https://img.shields.io/badge/Next.js-14.2.28-090D16?style=for-the-badge&logo=next.js&logoColor=38BDF8" alt="Next.js" />
    &nbsp;&nbsp;
    <img src="https://img.shields.io/badge/React-18-090D16?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
    &nbsp;&nbsp;
    <img src="https://img.shields.io/badge/TypeScript-5-090D16?style=for-the-badge&logo=typescript&logoColor=38BDF8" alt="TypeScript" />
    &nbsp;&nbsp;
    <img src="https://img.shields.io/badge/Clerk-Auth-090D16?style=for-the-badge&logo=clerk&logoColor=A855F7" alt="Clerk" />
    &nbsp;&nbsp;
    <img src="https://img.shields.io/badge/Stream-Video_SDK-090D16?style=for-the-badge&logo=stream&logoColor=0E78F9" alt="Stream" />
    &nbsp;&nbsp;
    <img src="https://img.shields.io/badge/Tailwind_CSS-3-090D16?style=for-the-badge&logo=tailwind-css&logoColor=38BDF8" alt="Tailwind CSS" />
    &nbsp;&nbsp;
    <img src="https://img.shields.io/badge/Netlify-Deploy-090D16?style=for-the-badge&logo=netlify&logoColor=00C7B7" alt="Netlify" />
  </p>

  <br /><br />

  <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="Animated Divider" />

</div>

<br /><br />

## 📖 Introduction

<br />

**YOOM** is a full-stack, Zoom-inspired video conferencing web application built for fast, secure, and modern virtual meetings. Powered by **Next.js 14 (App Router)**, **TypeScript**, **Clerk Authentication**, and the **Stream Video SDK**, it delivers a sleek dark-mode experience where users can launch instant calls, schedule future meetings, share their screens, and watch cloud recordings directly in the browser.

Anyone viewing this repository can follow the sections below to install the project, configure `.env.local` with free Clerk and Stream keys, run the app locally, and deploy it live on **Netlify**.

<br /><br />

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="Animated Divider" />

<br /><br />

## ✨ Key Features

<br />

| Icon | Feature | Detailed Description |
| :---: | :--- | :--- |
| 🔐 | **Secure Authentication** | Complete sign-in, sign-up, and session handling via **Clerk**, with automatic route protection (`middleware.ts`). |
| 📹 | **HD Video & Audio Calls** | Crystal-clear, low-latency real-time video and audio communication powered by **Stream Video SDK**. |
| 🆕 | **Instant Meetings** | Launch a live meeting room in one click and copy the invite link to share immediately. |
| 📅 | **Schedule Meetings** | Plan upcoming meetings with a custom date/time picker and description, then share the link in advance. |
| 📆 | **Upcoming Meetings** | View all scheduled future calls in one organized dashboard and start them on time. |
| ⏮️ | **Previous Meetings** | Browse a complete log of past video sessions. |
| 🎥 | **Cloud Recordings** | Record meetings live and stream/review saved recordings directly inside the app. |
| 🏠 | **Personal Meeting Room** | Every user receives a permanent, dedicated meeting room link ready for quick catch-ups. |
| 🎛️ | **In-Call Controls** | Mute/unmute mic, toggle camera, screen sharing, participant list, grid/speaker layout switcher, and call end controls. |
| 🌙 | **Responsive Dark UI** | Clean, distraction-free dark interface crafted with **Tailwind CSS** and **Shadcn UI** for mobile and desktop. |

<br /><br />

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="Animated Divider" />

<br /><br />

## 🛠️ Tech Stack

<br />

<div align="center">
  <img src="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,nodejs,git,github,netlify&perline=8" alt="Tech Icons" />
</div>

<br /><br />

| Icon | Category | Technology | Purpose |
| :---: | :--- | :--- | :--- |
| ⚡ | **Framework** | Next.js 14 (`^14.2.28`) | App Router, Server Actions, and optimized rendering |
| ⚛️ | **UI & Language** | React 18 & TypeScript | Modular, type-safe component architecture |
| 🎨 | **Styling** | Tailwind CSS & Shadcn UI | Responsive dark-mode UI components and layouts |
| 🔐 | **Authentication** | Clerk (`@clerk/nextjs`) | User management, OAuth/Email login, and route middleware |
| 📹 | **Video Engine** | Stream Video SDK | Real-time WebRTC calls, screen sharing, and recordings |
| 🌐 | **Hosting** | Netlify | Continuous deployment and serverless Next.js hosting |

<br /><br />

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="Animated Divider" />

<br /><br />
