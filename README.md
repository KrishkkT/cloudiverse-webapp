# 🌌 Cloudiverse Architect

Welcome to the repository for **Cloudiverse Architect**, a cloud architecture decision studio designed to help developers and teams design, compare, and export production-ready cloud infrastructure using plain language. 

This repository is built with **React**, **Vite**, and **Tailwind CSS**. It is fully responsive, features sleek modern dark-mode visuals, and integrates interactive charts, syntax-highlighted code editors, and multi-zone layouts.

---

## 🚀 Key Features

- **🌐 Interactive Workspace Selector**: A card-based dashboard layout showing active cloud architecture projects, provider badges, current status, and estimated budget ranges.
- **🎨 3-Zone Architecture Canvas**:
  - **Context Bar (Top)**: Real-time project tracking, cloud provider configuration (AWS, GCP, Azure), and active architecture variant display.
  - **Decision Rail (Left)**: Progress-based navigation sidebar to guide users through each phase of cloud architecture planning.
  - **Main Canvas (Center)**: Dynamic six-state interactive viewport displaying topological information and AI suggestions.
  - **Insight Pane (Right)**: Rich metadata, reasoning panels, cost details, and step-by-step optimization logs.
- **⚡ AI Command Dock**: A floating AI prompt bar allowing engineers to refine, expand, or modify architectures using natural language commands.
- **📊 Cloud Provider Comparison**: Visual, side-by-side comparisons of services across major cloud providers (AWS, Azure, GCP) with specifications, pros/cons, and pricing.
- **🎛️ Cost Estimation Engine**: Charts showing cost breakdowns by resource category, monthly trends, and cost-saving opportunities.
- **📜 Terraform Exporter**: Syntax-highlighted code viewer with clipboard copy support and one-click ZIP download for production deployment.
- **🔐 Premium Authentication**: Login and registration views styled with sleek input validation.

---

## 🎨 Design & Theme System

The user interface uses a custom dark-mode aesthetic with modern typography and glowing state highlights:

- **Canvas Background**: `#0B0E13` (Deep space blue-black)
- **Surfaces & Panels**: `#121621` (Sleek slate-blue panels)
- **Elevated Components & Cards**: `#171C28` (Elevated interactive surfaces)
- **Borders & Rules**: `#1F2433` (Subtle divider border)
- **Accent Primary**: `#4F7CFF` (Bright electric blue for main actions)
- **Accent Secondary (Success)**: `#22C55E` (Emerald green for active/verified states)
- **Accent Warning**: `#F59E0B` (Amber gold for cost limits/variant differences)

---

## 🛠️ Tech Stack & Dependencies

- **Core**: React 18 (Functional Components, Hooks, Context API)
- **Build Tool**: Vite (Fast HMR and optimized asset compiling)
- **Styling**: Tailwind CSS & PostCSS
- **Routing**: `react-router-dom`
- **Data Visualization**: `recharts` (Responsive SVG charts)
- **Forms**: `react-hook-form`
- **HTTP Client**: `axios` (For backend API communication)
- **Code Highlighting**: `react-syntax-highlighter` (Prism theme formatting)
- **Icons**: `lucide-react`
- **Notifications**: `react-toastify`

---

## ⚙️ Getting Started

### 📋 Prerequisites

Make sure you have **Node.js** (v18+) and **npm** installed on your system.

### 🔧 Installation

1. Clone or download this repository folder.
2. Navigate into the folder:
   ```bash
   cd cloudiverse-webapp
   ```
3. Install the dependencies:
   ```bash
   npm install
   ```

### 💻 Running Locally

Start the development server with Hot Module Replacement (HMR):
```bash
npm run dev
```
Open your browser and navigate to `http://localhost:3000` (or the port output by the console).

### 🏗️ Building for Production

Compile the production bundle:
```bash
npm run build
```
This outputs production-optimized static files in the `/dist` directory.

---

## 🌐 Deployment

This web app is configured for seamless deployment on hosting platforms like **Vercel**:

1. Link this directory to your Vercel account.
2. Configure the Build Command as `npm run build` and Output Directory as `dist`.
