<!DOCTYPE html>  <html lang="en">  
<head>  
  <meta charset="UTF-8">  
  <meta name="viewport" content="width=device-width, initial-scale=1.0">  
  <title>Alex Chen | UI/UX Designer & Developer</title>  
  <style>  
    /* CUSTOM VARIABLES & RESET */  
    :root {  
      --bg-color: #0d0e12;  
      --card-bg: #161820;  
      --text-main: #f3f4f6;  
      --text-muted: #9ca3af;  
      --accent-color: #00bfff;  
      --accent-hover: #0099cc;  
      --error-color: #ef4444;  
      --success-color: #10b981;  
      --font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;  
    }  * {  
  box-sizing: border-box;  
  margin: 0;  
  padding: 0;  
}  

html {  
  scroll-behavior: smooth;  
}  

body {  
  background-color: var(--bg-color);  
  color: var(--text-main);  
  font-family: var(--font-family);  
  line-height: 1.6;  
  padding: 0 20px;  
}  

/* NAVIGATION */  
header {  
  position: fixed;  
  top: 0;  
  left: 0;  
  width: 100%;  
  background-color: rgba(13, 14, 18, 0.85);  
  backdrop-filter: blur(10px);  
  z-index: 1000;  
  border-bottom: 1px solid #1e2230;  
}  

nav {  
  max-width: 1100px;  
  margin: 0 auto;  
  padding: 20px;  
  display: flex;  
  justify-content: space-between;  
  align-items: center;  
}  

.logo {  
  font-weight: 700;  
  font-size: 1.2rem;  
  letter-spacing: 1px;  
}  

.logo span {  
  color: var(--accent-color);  
}  

.nav-links {  
  display: flex;  
  list-style: none;  
  gap: 25px;  
}  

.nav-links a {  
  color: var(--text-muted);  
  text-decoration: none;  
  font-size: 0.95rem;  
  transition: color 0.3s ease;  
}  

.nav-links a:hover {  
  color: var(--accent-color);  
}  

/* GLOBAL SECTION STYLES */  
section {  
  max-width: 900px;  
  margin: 0 auto;  
  padding: 100px 0;  
  border-bottom: 1px solid #1e2230;  
}  

section:last-of-type {  
  border-bottom: none;  
}  

h2 {  
  font-size: 2.2rem;  
  margin-bottom: 40px;  
  position: relative;  
  display: inline-block;  
}  

h2::after {  
  content: '';  
  position: absolute;  
  left: 0;  
  bottom: -10px;  
  width: 40px;  
  height: 4px;  
  background-color: var(--accent-color);  
  border-radius: 2px;  
}  

/* HERO SECTION */  
.hero {  
  min-height: 100vh;  
  display: flex;  
  flex-direction: column;  
  justify-content: center;  
  align-items: flex-start;  
  border-bottom: 1px solid #1e2230;  
  padding-top: 60px;  
  animation: fadeIn 1s ease-out;  
}  

.hero h1 {  
  font-size: 3.5rem;  
  font-weight: 800;  
  margin-bottom: 20px;  
  line-height: 1.2;  
}  

.hero h1 span {  
  color: var(--accent-color);  
}  

.hero p {  
  font-size: 1.25rem;  
  color: var(--text-muted);  
  max-width: 600px;  
  margin-bottom: 40px;  
}  

.btn {  
  display: inline-block;  
  background-color: var(--accent-color);  
  color: #000;  
  font-weight: 600;  
  padding: 14px 28px;  
  border-radius: 6px;  
  text-decoration: none;  
  border: none;  
  cursor: pointer;  
  font-size: 1rem;  
  transition: background-color 0.3s ease, transform 0.2s ease;  
}  

.btn:hover {  
  background-color: var(--accent-hover);  
  transform: translateY(-2px);  
}  

/* PROJECTS SECTION */  
.projects-grid {  
  display: grid;  
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));  
  gap: 25px;  
}  

.card {  
  background-color: var(--card-bg);  
  padding: 30px;  
  border-radius: 12px;  
  border: 1px solid #232634;  
  display: flex;  
  flex-direction: column;  
  justify-content: space-between;  
  transition: transform 0.3s ease, border-color 0.3s ease;  
}  

.card:hover {  
  transform: translateY(-5px);  
  border-color: var(--accent-color);  
}  

.card h3 {  
  font-size: 1.4rem;  
  margin-bottom: 15px;  
}  

.card p {  
  color: var(--text-muted);  
  font-size: 0.95rem;  
  margin-bottom: 20px;  
}  

/* TECH STACK TAGS */  
.tags {  
  display: flex;  
  flex-wrap: wrap;  
  gap: 8px;  
}  

.tag {  
  background-color: #1f2335;  
  color: var(--accent-color);  
  font-size: 0.75rem;  
  font-weight: 600;  
  padding: 4px 10px;  
  border-radius: 4px;  
  text-transform: uppercase;  
  letter-spacing: 0.5px;  
}  

/* ABOUT SECTION */  
#about p {  
  font-size: 1.15rem;  
  color: var(--text-muted);  
  max-width: 750px;  
}  

/* CONTACT SECTION & FORM */  
.contact-container {  
  max-width: 600px;  
}  

.form-group {  
  margin-bottom: 20px;  
  position: relative;  
}  

.form-group label {  
  display: block;  
  font-size: 0.9rem;  
  margin-bottom: 8px;  
  color: var(--text-main);  
}  

.form-group input,  
.form-group textarea {  
  width: 100%;  
  background-color: var(--card-bg);  
  border: 1px solid #232634;  
  color: var(--text-main);  
  padding: 12px 16px;  
  border-radius: 6px;  
  font-family: var(--font-family);  
  font-size: 1rem;  
  transition: border-color 0.3s ease;  
}  

.form-group input:focus,  
.form-group textarea:focus {  
  outline: none;  
  border-color: var(--accent-color);  
}  

.error-msg {  
  color: var(--error-color);  
  font-size: 0.8rem;  
  margin-top: 5px;  
  display: none;  
}  

.form-group.invalid input,  
.form-group.invalid textarea {  
  border-color: var(--error-color);  
}  

.form-group.invalid .error-msg {  
  display: block;  
}  

#form-status {  
  margin-top: 15px;  
  font-size: 1rem;  
  font-weight: 600;  
  display: none;  
}  

#form-status.success {  
  color: var(--success-color);  
  display: block;  
}  

/* FOOTER & SOCIAL LINKS */  
footer {  
  text-align: center;  
  padding: 60px 20px;  
  border-top: 1px solid #1e2230;  
  max-width: 1100px;  
  margin: 0 auto;  
}  

.social-links {  
  display: flex;  
  justify-content: center;  
  list-style: none;  
  gap: 20px;  
  margin-bottom: 20px;  
}  

.social-links a {  
  color: var(--text-muted);  
  text-decoration: none;  
  font-size: 0.95rem;  
  font-weight: 600;  
  transition: color 0.3s ease;  
}  

.social-links a:hover {  
  color: var(--accent-color);  
}  

.copyright {  
  color: #4b5563;  
  font-size: 0.9rem;  
}  

/* ANIMATIONS */  
@keyframes fadeIn {  
  from { opacity: 0; transform: translateY(20px); }  
  to { opacity: 1; transform: translateY(0); }  
}  

/* RESPONSIVE DESIGN */  
@media (max-width: 768px) {  
  .hero h1 { font-size: 2.5rem; }  
  .hero p { font-size: 1.1rem; }  
  section { padding: 60px 0; }  
}

  </style>  
</head>  
<body>    <!-- NAVIGATION HEADER -->    <header>  
    <nav>  
      <div class="logo">AC<span>.</span></div>  
      <ul class="nav-links">  
        <li><a href="#home">Home</a></li>  
        <li><a href="#projects">Projects</a></li>  
        <li><a href="#about">About</a></li>  
        <li><a href="#contact">Contact</a></li>  
      </ul>  
    </nav>  
  </header>    <!-- HERO SECTION -->    <section id="home" class="hero">  
    <h1>Hello, I'm <span>Alex Chen</span></h1>  
    <p>  
      Freelance UI/UX Designer & Front-End Developer crafting  
      highly interactive, pixel-perfect digital experiences.  
    </p>  
    <a href="#projects" class="btn">View My Work</a>  
  </section>    <!-- PROJECTS SECTION -->    <section id="projects">  
    <h2>Featured Projects</h2>  
    <div class="projects-grid">  <div class="card">  
    <div>  
      <h3>CryptoVault</h3>  
      <p>  
        A secure cryptocurrency wallet interface focused on  
        intuitive asset management, real-time portfolio insights,  
        and enterprise-grade user experience.  
      </p>  
    </div>  
    <div class="tags">  
      <span class="tag">React</span>  
      <span class="tag">TypeScript</span>  
      <span class="tag">Figma</span>  
    </div>  
  </div>  

  <div class="card">  
    <div>  
      <h3>EcoTrack</h3>  
      <p>  
        A mobile application designed to help users monitor and  
        reduce their personal carbon footprint through actionable  
        sustainability insights.  
      </p>  
    </div>  
    <div class="tags">  
      <span class="tag">React Native</span>  
      <span class="tag">Node.js</span>  
      <span class="tag">UI Design</span>  
    </div>  
  </div>  

  <div class="card">  
    <div>  
      <h3>Nova UI</h3>  
      <p>  
        A minimalist open-source design system providing scalable,  
        reusable UI components for modern web applications.  
      </p>  
    </div>  
    <div class="tags">  
      <span class="tag">HTML5</span>  
      <span class="tag">CSS3</span>  
      <span class="tag">Storybook</span>  
    </div>  
  </div>  

</div>

  </section>    <!-- ABOUT SECTION -->    <section id="about">  
    <h2>About Me</h2>  
    <p>  
      I am a freelance UI/UX designer and front-end developer based  
      in <span style="color:#00bfff;">San Francisco</span>. I specialize  
      in building highly interactive, pixel-perfect digital experiences  
      that blend aesthetic minimalism with robust functionality.  
    </p>  
    <br>  
    <p>  
      My approach combines thoughtful user experience design with  
      modern front-end technologies to create products that are  
      both visually compelling and exceptionally usable.  
    </p>  
  </section>    <!-- CONTACT SECTION -->    <section id="contact">  
    <h2>Get In Touch</h2>  
    <div class="contact-container">  
      <form id="portfolio-form" novalidate>  <div class="form-group">  
      <label id="label-name" for="user-name">Name</label>
