# 🎨 Multi-Theme Switcher App

This is a React + TypeScript web application that allows users to switch between **three visually distinct themes**. Each theme changes the layout, fonts, colors, and overall structure of the app.

---

## 🚀 Features

- 🖼️ **Three Unique Themes**:
  - **Theme 1 (Default)**: Minimalist layout, light background, Inter font
  - **Theme 2**: Dark mode layout with sidebar, Merriweather serif font
  - **Theme 3**: Colorful card-based layout, Pacifico playful font
- 🌓 Theme switching with **Context API**
- 💾 Theme persists using `localStorage`
- 📱 Fully responsive (Mobile + Desktop)
- ⚙️ Built with **Vite + Tailwind CSS**
- 🔄 Smooth animated transitions between themes
- 🌐 Routes: `/`, `/about`, `/contact`
- 🔗 Uses [FakeStoreAPI](https://fakestoreapi.com/products) to fetch dummy product data

---

## 🧱 Folder Structure

multi-theme-switcher/
├── public/ # Static assets
├── src/
│ ├── components/ # Header and card components
│ ├── context/ # ThemeContext setup
│ ├── layouts/ # Default, Dark, Colorful layouts
│ ├── pages/ # Home, About, Contact
│ ├── styles/ # Tailwind and custom theme CSS
│ ├── App.tsx # App routes + layout handler
│ ├── main.tsx # Vite entry point
│ └── index.css # Tailwind base styles
├── index.html # Main HTML
├── tailwind.config.js # Tailwind configuration
├── postcss.config.js # PostCSS setup
├── tsconfig.json # TypeScript config
├── vite.config.ts # Vite configuration
└── README.md # You're here!

---

## install pacakege

npm install react react-dom react-router-dom
npm install axios

npm install tailwindcss postcss autoprefixer
npx tailwindcss init -p

## for css

@import url('https://fonts.googleapis.com/css2?family=Inter&family=Merriweather&family=Pacifico&display=swap');


---

## run server

npm run dev

Live project link: https://anilhipsterassignment.vercel.app/

github link : https://github.com/aniljiA1/anilhipsterassignment.git

---

🧪 Test Credentials
No login required — public theme-based pages only.

🧩 Tech Stack
⚛️ React + TypeScript

⚡ Vite

🎨 Tailwind CSS

🧠 Context API

🌈 Google Fonts (Inter, Merriweather, Pacifico)

📦 FakeStore API

📝 Future Improvements
System theme detection

More theme variants (Seasonal, Business, etc.)

Theme preview thumbnails

Accessibility improvements

👤 Author
Anil Kumar
Full Stack Developer
📧 eeeanilkumar1995@gmail.com
📱 +91-8750427198
📍 India
