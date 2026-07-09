# Premium Personal Portfolio Website

An ultra-premium, modern, responsive developer portfolio website built for **Soundharajan M** utilizing React 19, Vite, TypeScript, Tailwind CSS, Framer Motion, and React Three Fiber (Three.js).

## 🚀 Tech Stack

- **Framework**: React 19 + Vite (for high-speed HMR development)
- **Programming Language**: TypeScript
- **Styling**: Tailwind CSS + Custom CSS Variables (supporting dark theme by default with light mode support)
- **3D Graphics**: Three.js, React Three Fiber (`@react-three/fiber`), `@react-three/drei`
- **Animations**: Framer Motion (for spring card tilts, smooth timeline entries, alerts, transitions)
- **Scrolling**: Lenis (for a smooth-scrolling experience)
- **Icons**: Lucide React + React Icons (Fa Icons)
- **Services**: EmailJS Form Delivery

---

## 📂 Project Structure

```bash
portflio/
├── public/                 # Static assets
│   ├── favicon.svg         # Brand logo favicon
│   ├── profile.jpg         # User portrait photo
│   └── Soundharajan_M_Resume.pdf  # Downloadable PDF Resume
├── src/
│   ├── assets/             # SVGs and static visual files
│   ├── components/         # Reusable structural blocks
│   │   ├── canvas/         # React Three Fiber 3D Canvas views
│   │   │   ├── FloatingObjects.tsx  # 3D floating mesh elements
│   │   │   └── Scene3D.tsx         # R3F Canvas and spotlight light sources
│   │   ├── About.tsx       # Bio summary and visual numeric milestones
│   │   ├── Certifications.tsx      # Filtering & searchable certificate gallery
│   │   ├── Contact.tsx     # Validation contact card with EmailJS integrations
│   │   ├── CustomCursor.tsx # Interactive magnetic pointer
│   │   ├── Education.tsx   # Detailed vertical timeline
│   │   ├── Footer.tsx      # Link directory, copyrights, and back-to-top buttons
│   │   ├── GitHubStats.tsx # Mock GitHub contribution matrix and repository cards
│   │   ├── Hero.tsx        # Landing section with typing headers and 3D tilting portrait
│   │   ├── Internship.tsx  # Interactive work timeline
│   │   ├── Loader.tsx      # Intro transition percentage pre-loader
│   │   ├── Navbar.tsx      # Sticky glassmorphic header navigation
│   │   ├── Projects.tsx    # Responsive grid of 3D hover-tilt cards
│   │   └── ThemeToggle.tsx # Theme light/dark class toggle
│   ├── config/             # Config configurations
│   │   ├── emailjs.ts      # Contact Form EmailJS parameters
│   │   └── portfolioData.ts # Unified repository of personal details
│   ├── App.tsx             # Parent root file coordinating states and Lenis
│   ├── index.css           # Global directives, glass elements, and custom scrollbar
│   └── main.tsx            # DOM root client setup
├── package.json            # Script parameters and dependencies
├── tailwind.config.ts      # Tailwind configuration rules
├── vite.config.ts          # Vite build details
└── tsconfig.json           # Compiler rules
```

---

## 🛠️ Configuration Details

### 1. Activating the Contact Form (EmailJS)
Open [src/config/emailjs.ts](file:///c:/Users/SOUNDHARAJAN/OneDrive/Desktop/portflio/src/config/emailjs.ts) and replace the default values with your EmailJS service credentials:
```typescript
export const EMAILJS_CONFIG = {
  SERVICE_ID: "YOUR_SERVICE_ID",
  TEMPLATE_ID: "YOUR_TEMPLATE_ID",
  PUBLIC_KEY: "YOUR_PUBLIC_KEY"
};
```

### 2. Updating Profile Data
All profile records, skills percentage values, timeline milestones, certifications lists, and project descriptions are stored in a centralized file. You can easily edit or append items inside [src/config/portfolioData.ts](file:///c:/Users/SOUNDHARAJAN/OneDrive/Desktop/portflio/src/config/portfolioData.ts).

### 3. Adding Your Downloadable Resume PDF
Place your resume PDF inside the `public/` directory and rename it to `Soundharajan_M_Resume.pdf`.

---

## 💻 Running the Project Locally

1. **Install Dependencies**:
   ```bash
   npm install --legacy-peer-deps
   ```

2. **Start the Development Server**:
   ```bash
   npm run dev
   ```

3. **Build for Production**:
   ```bash
   npm run build
   ```
   The built assets will be created in the `dist/` folder, ready for deployment.
