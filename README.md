[index.html](https://github.com/user-attachments/files/28776692/index.html)
[style.css](https://github.com/user-attachments/files/28776693/style.css)
*{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Plus Jakarta Sans', sans-serif;
    scroll-behavior: smooth;
}

:root {
    --bg-pure-black: #000000;
    --bg-deep-gray: #0a0a0a;
    --bg-card: #121212;
    --bg-card-hover: #1a1a1a;
    --border-color: #222222;
    
    --text-white: #ffffff;
    --text-silver: #f1f5f9;
    --text-muted: #8e8e93;
}

body {
    background-color: var(--bg-pure-black);
    color: var(--text-white);
    line-height: 1.6;
    -webkit-font-smoothing: antialiased;
}

.container {
    max-width: 1150px;
    margin: 0 auto;
    padding: 0 24px;
}

/* ==========================================================================
   HEADER / NAVIGATION
   ========================================================================== */
.header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px 5%;
    background-color: rgba(0, 0, 0, 0.85);
    position: sticky;
    top: 0;
    z-index: 100;
    border-bottom: 1px solid var(--border-color);
    backdrop-filter: blur(12px);
}

.logo {
    font-size: 18px;
    font-weight: 700;
    letter-spacing: 2px;
}

.logo span {
    color: var(--text-muted);
    font-weight: 400;
}

nav a {
    color: var(--text-muted);
    text-decoration: none;
    margin-left: 30px;
    font-size: 12px;
    font-weight: 600;
    letter-spacing: 1.5px;
    transition: color 0.2s ease;
}

nav a:hover {
    color: var(--text-white);
}

/* ==========================================================================
   HERO SECTION (Balanced Text & Image)
   ========================================================================== */
.hero {
    min-height: 80vh;
    display: flex;
    align-items: center;
    padding: 60px 0;
    background: linear-gradient(180deg, #0d0d0d 0%, var(--bg-pure-black) 100%);
}

.hero-layout {
    display: table;
    width: 100%;
}

.hero-text-side {
    display: table-cell;
    width: 60%;
    vertical-align: middle;
    padding-right: 40px;
}

.hero-image-side {
    display: table-cell;
    width: 40%;
    vertical-align: middle;
    text-align: right;
}

.badge {
    background-color: #111111;
    color: var(--text-white);
    border: 1px solid var(--border-color);
    padding: 6px 14px;
    border-radius: 4px;
    font-size: 11px;
    font-weight: 600;
    letter-spacing: 1px;
    display: inline-block;
    margin-bottom: 20px;
    text-transform: uppercase;
}

.hero-text-side h1 {
    font-size: 44px;
    font-weight: 700;
    letter-spacing: -1.5px;
    line-height: 1.15;
    margin-bottom: 20px;
}

.hero-text-side .highlight {
    color: var(--text-muted);
}

.hero-text-side p {
    color: var(--text-muted);
    font-size: 17px;
    margin-bottom: 35px;
    max-width: 540px;
}

/* PROFILE IMAGE FRAME */
.profile-frame {
    width: 280px;
    height: 340px;
    display: inline-block;
    border-radius: 12px;
    border: 1px solid var(--border-color);
    overflow: hidden;
    background-color: var(--bg-card);
    box-shadow: 0 20px 40px rgba(0,0,0,0.5);
}

.profile-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

/* BUTTONS */
.hero-buttons {
    display: flex;
    gap: 15px;
}

.btn {
    padding: 12px 28px;
    border-radius: 4px;
    font-size: 14px;
    font-weight: 600;
    text-decoration: none;
    transition: all 0.2s ease;
}

.btn-primary {
    background-color: var(--text-white);
    color: var(--bg-pure-black);
}

.btn-primary:hover {
    background-color: #e2e8f0;
    transform: translateY(-1px);
}

.btn-secondary {
    border: 1px solid var(--border-color);
    color: var(--text-white);
    background-color: transparent;
}

.btn-secondary:hover {
    background-color: #111111;
    border-color: #444444;
}

/* ==========================================================================
   SECTIONS GENERAL STYLING
   ========================================================================== */
.section {
    padding: 90px 0;
}

.dark-bg {
    background-color: var(--bg-deep-gray);
}

.border-top {
    border-top: 1px solid var(--border-color);
}

.section-subtitle {
    display: block;
    color: var(--text-muted);
    font-size: 11px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 2px;
    margin-bottom: 10px;
    text-align: center;
}

.section-title {
    font-size: 28px;
    font-weight: 700;
    margin-bottom: 50px;
    text-align: center;
    letter-spacing: -0.5px;
}

.about-text {
    max-width: 720px;
    margin: 0 auto;
    font-size: 16px;
    color: var(--text-muted);
    text-align: center;
    line-height: 1.8;
}

/* ==========================================================================
   SKILLS & TOOLS DESIGN (Visual Badges)
   ========================================================================== */
.skills-grid {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 15px;
    max-width: 800px;
    margin: 0 auto;
}

.skill-badge {
    background-color: var(--bg-card);
    border: 1px solid var(--border-color);
    padding: 14px 24px;
    border-radius: 6px;
    display: flex;
    align-items: center;
    gap: 12px;
    transition: all 0.2s ease;
}

.skill-badge:hover {
    border-color: #444444;
    background-color: var(--bg-card-hover);
    transform: translateY(-2px);
}

.skill-icon {
    font-size: 18px;
}

.skill-name {
    font-size: 14px;
    font-weight: 600;
    color: var(--text-silver);
}

/* ==========================================================================
   SERVICES CARDS
   ========================================================================== */
.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 30px;
}

.card {
    background-color: var(--bg-deep-gray);
    border: 1px solid var(--border-color);
    padding: 45px 35px;
    border-radius: 6px;
    transition: all 0.2s ease;
}

.card:hover {
    border-color: #333333;
    background-color: var(--bg-card);
}

.card-icon {
    font-size: 28px;
    color: var(--text-muted);
    margin-bottom: 20px;
}

.card h3 {
    font-size: 18px;
    font-weight: 600;
    margin-bottom: 12px;
}

.card p {
    color: var(--text-muted);
    font-size: 14px;
    line-height: 1.7;
}

/* ==========================================================================
   PORTFOLIO WORK GRID
   ========================================================================== */
.portfolio-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
    gap: 30px;
}

.portfolio-card {
    background-color: var(--bg-pure-black);
    border: 1px solid var(--border-color);
    border-radius: 8px;
    overflow: hidden;
    display: flex;
    flex-direction: column;
    transition: border-color 0.2s ease;
}

.portfolio-card:hover {
    border-color: #444444;
}

/* Featured item sizes up (yung may image) */
.featured-project {
    grid-column: span 2;
}

@media (max-width: 900px) {
    .featured-project {
        grid-column: span 1;
    }
}

.project-img-container {
    width: 100%;
    height: 340px; /* Mas malaki para kitang-kita ang ganda ng screen structure */
    background-color: #050505;
    overflow: hidden;
    border-bottom: 1px solid var(--border-color);
}

.project-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: top center; /* Finocus natin sa login container */
}

.project-info {
    padding: 30px;
    display: flex;
    flex-direction: column;
    flex-grow: 1;
}

.no-img-layout {
    min-height: 240px;
    justify-content: space-between;
}

.project-info h3 {
    font-size: 18px;
    font-weight: 600;
    margin-bottom: 12px;
}

.project-info p {
    color: var(--text-muted);
    font-size: 14px;
    margin-bottom: 25px;
    line-height: 1.7;
}

/* TOOLS DISPLAY SPANS */
.tools-used {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: auto;
}

.tools-used span {
    background-color: #111111;
    border: 1px solid var(--border-color);
    color: var(--text-muted);
    padding: 4px 10px;
    border-radius: 3px;
    font-size: 11px;
    font-weight: 500;
}

/* ==========================================================================
   CONTACT & FOOTER
   ========================================================================== */
.contact-container {
    text-align: center;
}

.contact-container p {
    color: var(--text-muted);
    max-width: 580px;
    margin: 0 auto 40px auto;
}

.contact-details {
    display: flex;
    flex-direction: column;
    gap: 20px;
    align-items: center;
}

.contact-item {
    display: flex;
    align-items: center;
    gap: 12px;
    font-size: 15px;
}

.contact-icon {
    font-size: 18px;
}

.contact-item a {
    color: var(--text-white);
    text-decoration: none;
    font-weight: 600;
    border-bottom: 1px dashed var(--text-muted);
}

.contact-item a:hover {
    color: var(--text-muted);
}

.footer {
    text-align: center;
    padding: 40px 0;
    border-top: 1px solid var(--border-color);
    font-size: 12px;
    color: #555555;
    letter-spacing: 0.5px;
}

/* ==========================================================================
   RESPONSIVE DESIGN (Table layouts fallback to block)
   ========================================================================== */
@media (max-width: 768px) {
    .header {
        flex-direction: column;
        gap: 15px;
        padding: 20px;
    }
    nav a {
        margin: 0 10px;
    }
    .hero-layout, .hero-text-side, .hero-image-side {
        display: block;
        width: 100%;
        text-align: center;
    }
    .hero-text-side {
        padding-right: 0;
        margin-bottom: 40px;
    }
    .hero-image-side {
        text-align: center;
    }
    .hero-text-side h1 {
        font-size: 32px;
    }
    .profile-frame {
        width: 240px;
        height: 290px;
    }
    .section {
        padding: 60px 0;
    }
}
