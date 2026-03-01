![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

### 📄 About the Project

This repository contains a premium, fully responsive landing page for **"Forma Studio"**, an architectural and design bureau. The project is a single-page application (SPA) created from scratch to demonstrate advanced front-end development skills.

### 🎯 Objective

The main goal was to develop a visually stunning and highly interactive landing page using modern technologies, without relying on heavy JS libraries like jQuery or Swiper.js. This project showcases a strong command of **Vanilla JavaScript** for DOM manipulation, state management, and creating complex interactive features, as well as expertise in **TailwindCSS** for building complex, responsive layouts with a focus on performance and UI/UX.

### 🛠️ Tech Stack

*   **HTML5** (Semantic and accessible markup)
*   **CSS3** & **TailwindCSS**
    *   **Utility-First Approach** for rapid and consistent development.
    *   **Flexbox & Grid** for building complex, adaptive layouts.
    *   **Custom Animations & Transitions** for smooth micro-interactions.
    *   **Responsive Design** (`@media` queries managed via Tailwind's breakpoints).
*   **JavaScript (ES6+)**
    *   **Vanilla JS** (Zero dependencies on frameworks like React/Vue or utility libraries like jQuery).
    *   **Intersection Observer API** for performance-optimized "on-scroll" animations.
    *   **DOM Manipulation** for creating dynamic components like sliders and modals.

### ⚡ Key Features

#### 1. Performance-Optimized Scroll Animations (Intersection Observer)

Elements gracefully appear on the screen as the user scrolls, which is achieved with the `IntersectionObserver` API. This approach is highly efficient as it doesn't block the main thread, ensuring a smooth user experience. When an element enters the viewport, a class is added to trigger a CSS animation.

#### 2. Custom Horizontal Slider (Vanilla JS)

The "Projects" section features a custom-built horizontal slider.
*   **Solution:** Instead of using a library like Swiper.js, the slider is powered by pure JavaScript. The logic is based on changing the `scrollLeft` property of the container using `scrollBy` with `behavior: 'smooth'`.
*   **Result:** A lightweight, fully functional, and touch-friendly slider that works seamlessly across all devices without extra bloat.

#### 3. Interactive Modals (Gallery & Notifications)

The project includes two types of modals, both implemented in Vanilla JS:
*   **Image Gallery Modal:** Clicking on a gallery image opens a responsive modal (lightbox) displaying the full-size image.
*   **Custom Notification Modal:** Submitting a form triggers a custom, beautifully animated notification to confirm the action, providing instant user feedback.

#### 4. Advanced UI/UX & Micro-interactions

The project is packed with small details that enhance the user experience:
*   **Responsive Burger Menu:** A mobile-friendly navigation menu with smooth CSS transitions for the icon and the menu itself.
*   **Sophisticated Hover Effects:** Custom underline animations, "magnetic" buttons, and subtle scaling effects on cards and images, all done with CSS.
*   **Dynamic Form Labels:** The form labels float up when the user starts typing, providing a clean and modern look.

### 🚀 How to Run

Open index.html as a Live server or open the link in the description.