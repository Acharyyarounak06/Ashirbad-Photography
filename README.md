Ashirbad Photography
A modern, responsive photography portfolio website built with React and Vite for Ashirbad Photography. The site showcases photography services, selected portfolio work, the team, and contact details in a warm, cinematic visual style.
Features
- Responsive layout for desktop, tablet, and mobile
- Full-screen hero section with rotating photography backgrounds
- Photography services showcase
- Portfolio gallery with category filters
- About/team section featuring the founders
- Contact section with direct contact information
- Smooth scrolling and reveal animations
- Elegant visual theme using crimson, ivory, and gold
- Local image assets for portfolio and team photography
Photography Services
- Wedding Photography
- Pre-wedding Photography
- Onnoprashon (Rice Ceremony)
- Baby Photography
- Upanayana
- Engagement Photography
- Model Shoots
- Other Events and Celebrations
Tech Stack
- React
- Vite
- JavaScript (ES Modules)
- CSS
- HTML
Getting Started
Prerequisites
Install Node.js (which includes npm).
Installation
Clone the repository:
git clone https://github.com/YOUR-USERNAME/ashirbad-photography.git
cd ashirbad-photography
Install dependencies:
npm install
Run the Development Server
npm run dev
Open the local URL printed in your terminal (usually http://localhost:5173).
Build for Production
npm run build
The production-ready files are generated in the dist/ directory.
Preview the Production Build
npm run preview
Project Structure
ashirbad-photography/
├── public/
│   ├── images/
│   │   ├── portfolio/
│   │   └── team/
│   ├── icons.svg
│   └── favicon.png
├── src/
│   ├── components/
│   │   ├── About.jsx
│   │   ├── Contact.jsx
│   │   ├── Footer.jsx
│   │   ├── Hero.jsx
│   │   ├── Marquee.jsx
│   │   ├── Navbar.jsx
│   │   ├── Portfolio.jsx
│   │   ├── Reveal.jsx
│   │   ├── Services.jsx
│   │   └── ...
│   ├── data/
│   │   └── content.js
│   ├── assets/
│   ├── App.jsx
│   ├── main.jsx
│   ├── index.css
│   └── styles.css
├── index.html
├── package.json
└── vite.config.js
Customization
- Services and portfolio content: Update the data in src/data/content.js.
- Team details and contact information: Update the relevant content/data and contact components in src/components/.
- Images: Replace or add images in the public/images/ and src/assets/ directories, then update the corresponding image paths/data.
- Styling: Adjust CSS in src/index.css and src/styles.css.
Deployment
This project can be deployed to platforms that support static frontend builds, such as Netlify, Vercel, or GitHub Pages.

For deployment, use:
- Build command: npm run build
- Publish directory: dist
License
This repository is provided for portfolio and project showcase purposes. Add a license file if you intend to define specific reuse and distribution permissions.
Made with care for Ashirbad Photography.
