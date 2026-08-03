## Ex02 Commercial Website
## Date:03/08/2026

NAME:HEMAPRIYAN.P

REG NO:212224040116
## AIM
To create a commercial website using CSS Flexbox.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for Homepage, Products / Services, About Us, Contact Details and User Account.

### STEP 5
Include social media links at the footer with copyright information.

### STEP 6
Define global styles for fonts, colors, and layout.

### STEP 7
Style the header, navigation bar, and sections.

### STEP 8
Use Flexbox for layout design.

### STEP 9
Add hover effects and transitions for interactivity.

### STEP 10
Add Images and Media.

### STEP 11
Use optimized images for a professional look.

### STEP 12
Open the HTML file in a browser to check layout and functionality.

### STEP 13
Fix styling issues and refine content placement.

### STEP 14
Deploy the website.

### STEP 15
Upload to GitHub Pages for free hosting.

## PROGRAM
### index.html
```

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Spidy Shop — Premium Commercial Tech</title>
  <link rel="stylesheet" href="style.css">
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
</head>
<body>

  <!-- Announcement Bar -->
  <div class="announcement-bar">
    <span>🕷️ <strong>SPIDY FESTIVAL SALE:</strong> Flat ₹1,500 OFF on orders above ₹10,000. Code: <code>SPIDYWEB</code></span>
  </div>

  <!-- Header / Navigation Bar -->
  <header class="main-header">
    <div class="container header-flex">
      <a href="#" class="logo">
        <span class="logo-mark">🕷️</span> SPIDY <span class="highlight">SHOP</span>
      </a>
      
      <nav class="nav-links">
        <a href="#hero" class="active">Home</a>
        <a href="#products">Store</a>
        <a href="#categories">Categories</a>
        <a href="#about">About</a>
      </nav>
      
      <div class="header-actions">
        <button class="icon-btn" aria-label="Search">
          <svg width="20" height="20" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path></svg>
        </button>
        <button class="cart-btn">
          <svg width="18" height="18" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z"></path></svg>
          Cart <span class="cart-badge">3</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Hero Section with CSS Background Image -->
  <section id="hero" class="hero-section">
    <div class="container hero-flex">
      <div class="hero-glass-card">
        <span class="hero-tag">🕷️ Official Spidy Store</span>
        <h1>Web-Slinging Speed & Precision.</h1>
        <p>Explore high-performance workspace gear, wireless audio, and custom mechanics designed for power users across India.</p>
        <div class="hero-cta">
          <a href="#products" class="btn btn-primary">Shop Collection</a>
          <a href="#deals" class="btn btn-secondary">Explore Offers</a>
        </div>
      </div>
    </div>
  </section>

  <!-- Category Banners Section -->
  <section id="categories" class="container categories-section">
    <div class="category-card cat-audio">
      <div class="cat-overlay"></div>
      <div class="cat-content">
        <h3>Pro Audio</h3>
        <p>Studio-grade ANC Headphones</p>
        <a href="#products" class="cat-link">Explore →</a>
      </div>
    </div>
    <div class="category-card cat-desk">
      <div class="cat-overlay"></div>
      <div class="cat-content">
        <h3>Desktops & Peripherals</h3>
        <p>Precision inputs & displays</p>
        <a href="#products" class="cat-link">Explore →</a>
      </div>
    </div>
  </section>

  <!-- Main Content / Product Grid -->
  <main class="container main-content">
    <div class="section-header">
      <div>
        <h2>Featured Spidy Gear</h2>
        <p>High-end hardware equipped with industry-leading specs.</p>
      </div>
      <div class="filter-pills">
        <button class="pill active">All</button>
        <button class="pill">Audio</button>
        <button class="pill">Displays</button>
        <button class="pill">Peripherals</button>
      </div>
    </div>

    <!-- Product Grid Container -->
    <div id="products" class="product-grid">

      <!-- Product Card 1 -->
      <article class="product-card">
        <div class="card-badge">Best Seller</div>
        <div class="card-image-wrapper">
          <img src="https://images.unsplash.com/photo-1505740420928-5e560c06d30e?auto=format&fit=crop&w=600&q=80" alt="Spidy Studio Pro ANC Headphones">
        </div>
        <div class="card-content">
          <span class="category">Audio</span>
          <h3 class="product-name">Spidy Studio Pro ANC Headphones</h3>
          <p class="product-desc">Active noise cancellation, 40-hour battery life, and custom spatial audio.</p>
          <div class="card-footer">
            <div class="price-box">
              <span class="price">₹14,999</span>
              <span class="old-price">₹18,999</span>
            </div>
            <button class="add-cart-btn">Add to Cart</button>
          </div>
        </div>
      </article>

      <!-- Product Card 2 -->
      <article class="product-card">
        <div class="card-image-wrapper">
          <img src="https://images.unsplash.com/photo-1527864550417-7fd91fc51a46?auto=format&fit=crop&w=600&q=80" alt="Spidy Speed Grip Wireless Mouse">
        </div>
        <div class="card-content">
          <span class="category">Peripherals</span>
          <h3 class="product-name">Spidy Speed Grip Wireless Mouse</h3>
          <p class="product-desc">26K DPI optical sensor with dual-mode fast scrolling and thumb toggles.</p>
          <div class="card-footer">
            <div class="price-box">
              <span class="price">₹3,499</span>
            </div>
            <button class="add-cart-btn">Add to Cart</button>
          </div>
        </div>
      </article>

      <!-- Product Card 3 -->
      <article class="product-card">
        <div class="card-badge new">New</div>
        <div class="card-image-wrapper">
          <img src="https://images.unsplash.com/photo-1587829741301-dc798b83add3?auto=format&fit=crop&w=600&q=80" alt="Spidy Red Tactile Keyboard">
        </div>
        <div class="card-content">
          <span class="category">Peripherals</span>
          <h3 class="product-name">Spidy Red Tactile Keyboard</h3>
          <p class="product-desc">Hot-swappable mechanical switches, solid aluminum frame, and RGB web lighting.</p>
          <div class="card-footer">
            <div class="price-box">
              <span class="price">₹7,999</span>
            </div>
            <button class="add-cart-btn">Add to Cart</button>
          </div>
        </div>
      </article>

      <!-- Product Card 4 -->
      <article class="product-card">
        <div class="card-image-wrapper">
          <img src="https://images.unsplash.com/photo-1527443224154-c4a3942d3acf?auto=format&fit=crop&w=600&q=80" alt="Spidy Vision 34 Curved Monitor">
        </div>
        <div class="card-content">
          <span class="category">Displays</span>
          <h3 class="product-name">Spidy Vision 34" Curved Monitor</h3>
          <p class="product-desc">144Hz refresh rate, 1ms response time, 99% DCI-P3 color gamut accuracy.</p>
          <div class="card-footer">
            <div class="price-box">
              <span class="price">₹42,999</span>
            </div>
            <button class="add-cart-btn">Add to Cart</button>
          </div>
        </div>
      </article>

    </div>
  </main>

  <!-- Newsletter CTA Section with Ambient Background Image -->
  <section class="newsletter-banner container">
    <div class="newsletter-content">
      <h2>Join the Spidy Club</h2>
      <p>Subscribe for exclusive drop alerts, member discounts, and priority stock access in India.</p>
      <form class="newsletter-form" onclick="event.preventDefault()">
        <input type="email" placeholder="Enter your email address..." required>
        <button type="submit">Subscribe Now</button>
      </form>
    </div>
  </section>

  <!-- Footer -->
  <footer class="main-footer">
    <div class="container footer-grid">
      <div class="footer-brand">
        <div class="logo">
          <span class="logo-mark">🕷️</span> SPIDY <span class="highlight">SHOP</span>
        </div>
        <p>Providing premium technology, audio gear, and peripheral setups tailored for developers and creators across India.</p>
      </div>

      <div class="footer-column">
        <h4>Explore Gear</h4>
        <a href="#">Audio Lineup</a>
        <a href="#">Curved Displays</a>
        <a href="#">Keyboards & Mice</a>
        <a href="#">Spidy Accessories</a>
      </div>

      <div class="footer-column">
        <h4>Customer Support</h4>
        <a href="#">Track Order</a>
        <a href="#">Shipping Policy (India)</a>
        <a href="#">Warranty Claims</a>
        <a href="#">Contact Support</a>
      </div>

      <div class="footer-column">
        <h4>Trust & Security</h4>
        <p class="trust-text">🔒 256-Bit SSL Encrypted Checkout. Express Shipping across India.</p>
      </div>
    </div>

    <div class="footer-bottom container">
      <p>&copy; 2026 Spidy Shop India Inc. All rights reserved.</p>
      <div class="footer-legal">
        <a href="#">Privacy Policy</a>
        <a href="#">Terms of Service</a>
        <a href="#">Cookie Preferences</a>
      </div>
    </div>
  </footer>

</body>
</html>


```
### style.css
```
/* --- Brand Tokens & Dark Aesthetic System --- */
:root {
  --font-family: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;
  
  --bg-color: #0b0f17;
  --surface-color: #131b2e;
  --surface-hover: #1c2742;
  
  --text-primary: #f8fafc;
  --text-secondary: #94a3b8;
  --text-muted: #64748b;
  
  /* Crimson Spidy Primary Theme */
  --brand-color: #e11d48;
  --brand-hover: #f43f5e;
  --brand-glow: rgba(225, 29, 72, 0.35);
  
  --border-color: rgba(255, 255, 255, 0.08);
  --border-light: rgba(255, 255, 255, 0.15);
  
  --radius-sm: 8px;
  --radius-md: 14px;
  --radius-lg: 24px;
  
  --shadow-lg: 0 20px 30px -10px rgba(0, 0, 0, 0.5);
  --glass-bg: rgba(19, 27, 46, 0.7);
  --glass-border: rgba(255, 255, 255, 0.12);
}

/* Global Styles */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: var(--font-family);
  background-color: var(--bg-color);
  color: var(--text-primary);
  line-height: 1.6;
  -webkit-font-smoothing: antialiased;
}

.container {
  max-width: 1240px;
  margin: 0 auto;
  padding: 0 24px;
  width: 100%;
}

/* --- Announcement Bar --- */
.announcement-bar {
  background: linear-gradient(90deg, #111827 0%, #e11d48 50%, #111827 100%);
  color: #ffffff;
  font-size: 13px;
  font-weight: 500;
  text-align: center;
  padding: 10px 16px;
  letter-spacing: 0.3px;
}

.announcement-bar code {
  background: rgba(0, 0, 0, 0.3);
  padding: 2px 6px;
  border-radius: 4px;
  font-family: monospace;
}

/* --- Header Section (Flexbox) --- */
.main-header {
  background-color: rgba(11, 15, 23, 0.85);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border-bottom: 1px solid var(--border-color);
  position: sticky;
  top: 0;
  z-index: 100;
}

.header-flex {
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 76px;
}

.logo {
  font-size: 20px;
  font-weight: 800;
  letter-spacing: 1.5px;
  display: flex;
  align-items: center;
  gap: 8px;
  color: var(--text-primary);
  text-decoration: none;
}

.logo .highlight {
  color: var(--brand-color);
}

.nav-links {
  display: flex;
  gap: 32px;
}

.nav-links a {
  text-decoration: none;
  color: var(--text-secondary);
  font-weight: 500;
  font-size: 15px;
  transition: color 0.2s ease;
}

.nav-links a:hover,
.nav-links a.active {
  color: var(--brand-color);
}

.header-actions {
  display: flex;
  align-items: center;
  gap: 16px;
}

.icon-btn {
  background: transparent;
  border: none;
  color: var(--text-secondary);
  cursor: pointer;
  padding: 8px;
  display: flex;
  align-items: center;
  border-radius: var(--radius-sm);
  transition: color 0.2s, background-color 0.2s;
}

.icon-btn:hover {
  color: var(--text-primary);
  background-color: rgba(255, 255, 255, 0.05);
}

.cart-btn {
  display: flex;
  align-items: center;
  gap: 8px;
  background-color: var(--brand-color);
  color: #fff;
  border: none;
  padding: 10px 18px;
  border-radius: var(--radius-md);
  font-weight: 600;
  font-size: 14px;
  cursor: pointer;
  box-shadow: 0 0 15px var(--brand-glow);
  transition: all 0.2s ease;
}

.cart-btn:hover {
  background-color: var(--brand-hover);
  transform: translateY(-1px);
}

.cart-badge {
  background-color: #ffffff;
  color: var(--brand-color);
  font-size: 12px;
  font-weight: 800;
  padding: 2px 7px;
  border-radius: 10px;
}

/* --- Hero Section with Background Image Overlay --- */
.hero-section {
  position: relative;
  padding: 96px 0;
  /* High-resolution tech setup background image with linear overlay gradient */
  background: linear-gradient(135deg, rgba(11, 15, 23, 0.92) 0%, rgba(11, 15, 23, 0.65) 60%, rgba(225, 29, 72, 0.25) 100%),
              url('https://images.unsplash.com/photo-1526738549149-8e07eca6c147?auto=format&fit=crop&w=1800&q=80') center/cover no-repeat;
  border-bottom: 1px solid var(--border-color);
}

.hero-flex {
  display: flex;
  align-items: center;
  justify-content: flex-start;
}

.hero-glass-card {
  max-width: 620px;
  background: var(--glass-bg);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid var(--glass-border);
  padding: 48px;
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-lg);
}

.hero-tag {
  display: inline-block;
  background: rgba(225, 29, 72, 0.15);
  border: 1px solid rgba(225, 29, 72, 0.3);
  color: var(--brand-hover);
  font-size: 13px;
  font-weight: 700;
  padding: 6px 16px;
  border-radius: 20px;
  margin-bottom: 20px;
}

.hero-glass-card h1 {
  font-size: 46px;
  font-weight: 800;
  line-height: 1.15;
  letter-spacing: -1px;
  margin-bottom: 20px;
  color: #ffffff;
}

.hero-glass-card p {
  font-size: 17px;
  color: var(--text-secondary);
  margin-bottom: 32px;
}

.hero-cta {
  display: flex;
  gap: 16px;
}

.btn {
  padding: 12px 28px;
  border-radius: var(--radius-md);
  font-weight: 600;
  font-size: 15px;
  text-decoration: none;
  transition: all 0.2s ease;
  display: inline-block;
}

.btn-primary {
  background-color: var(--brand-color);
  color: #fff;
  box-shadow: 0 4px 15px var(--brand-glow);
}

.btn-primary:hover {
  background-color: var(--brand-hover);
  transform: translateY(-2px);
}

.btn-secondary {
  background-color: rgba(255, 255, 255, 0.05);
  color: #fff;
  border: 1px solid var(--border-light);
}

.btn-secondary:hover {
  background-color: rgba(255, 255, 255, 0.1);
}

/* --- Category Banners with Background Images --- */
.categories-section {
  display: flex;
  gap: 24px;
  margin-top: -40px;
  position: relative;
  z-index: 10;
  flex-wrap: wrap;
}

.category-card {
  flex: 1 1 450px;
  height: 180px;
  border-radius: var(--radius-md);
  position: relative;
  overflow: hidden;
  display: flex;
  align-items: flex-end;
  padding: 28px;
  border: 1px solid var(--border-color);
  transition: transform 0.3s ease;
}

.category-card:hover {
  transform: translateY(-4px);
}

.cat-audio {
  background: url('https://images.unsplash.com/photo-1546435770-a3e426bf472b?auto=format&fit=crop&w=1000&q=80') center/cover no-repeat;
}

.cat-desk {
  background: url('https://images.unsplash.com/photo-1527443224154-c4a3942d3acf?auto=format&fit=crop&w=1000&q=80') center/cover no-repeat;
}

.cat-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(180deg, rgba(11, 15, 23, 0.2) 0%, rgba(11, 15, 23, 0.9) 100%);
}

.cat-content {
  position: relative;
  z-index: 2;
}

.cat-content h3 {
  font-size: 22px;
  font-weight: 700;
  color: #fff;
}

.cat-content p {
  color: var(--text-secondary);
  font-size: 14px;
  margin-bottom: 8px;
}

.cat-link {
  color: var(--brand-hover);
  font-weight: 600;
  font-size: 14px;
  text-decoration: none;
}

/* --- Main Product Grid --- */
.main-content {
  padding: 72px 24px;
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: 40px;
  flex-wrap: wrap;
  gap: 20px;
}

.section-header h2 {
  font-size: 30px;
  font-weight: 800;
  color: #fff;
}

.section-header p {
  color: var(--text-secondary);
  margin-top: 4px;
}

.filter-pills {
  display: flex;
  gap: 10px;
}

.pill {
  border: 1px solid var(--border-color);
  background: var(--surface-color);
  color: var(--text-secondary);
  padding: 8px 18px;
  border-radius: 20px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
}

.pill.active,
.pill:hover {
  background: var(--brand-color);
  color: #fff;
  border-color: var(--brand-color);
}

/* --- Product Cards (Flexbox) --- */
.product-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 24px;
}

.product-card {
  flex: 1 1 260px;
  max-width: 380px;
  background-color: var(--surface-color);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-md);
  overflow: hidden;
  position: relative;
  display: flex;
  flex-direction: column;
  transition: transform 0.3s ease, border-color 0.3s ease, box-shadow 0.3s ease;
}

.product-card:hover {
  transform: translateY(-6px);
  border-color: var(--border-light);
  box-shadow: var(--shadow-lg);
}

.card-badge {
  position: absolute;
  top: 14px;
  left: 14px;
  background-color: rgba(11, 15, 23, 0.85);
  backdrop-filter: blur(8px);
  color: #fff;
  font-size: 11px;
  font-weight: 700;
  padding: 4px 10px;
  border-radius: var(--radius-sm);
  z-index: 2;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  border: 1px solid var(--border-color);
}

.card-badge.new {
  background-color: var(--brand-color);
  border: none;
}

.card-image-wrapper {
  width: 100%;
  height: 240px;
  background-color: #0b0f17;
  overflow: hidden;
}

.card-image-wrapper img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
}

.product-card:hover .card-image-wrapper img {
  transform: scale(1.06);
}

.card-content {
  padding: 22px;
  display: flex;
  flex-direction: column;
  flex-grow: 1;
}

.category {
  font-size: 12px;
  font-weight: 700;
  text-transform: uppercase;
  color: var(--brand-color);
  margin-bottom: 6px;
  letter-spacing: 0.5px;
}

.product-name {
  font-size: 18px;
  font-weight: 700;
  color: #ffffff;
  margin-bottom: 8px;
}

.product-desc {
  font-size: 14px;
  color: var(--text-secondary);
  margin-bottom: 24px;
  flex-grow: 1;
  line-height: 1.5;
}

.card-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 16px;
  border-top: 1px solid var(--border-color);
  margin-top: auto;
}

.price-box {
  display: flex;
  align-items: baseline;
  gap: 8px;
}

.price {
  font-size: 19px;
  font-weight: 800;
  color: #ffffff;
}

.old-price {
  font-size: 14px;
  color: var(--text-muted);
  text-decoration: line-through;
}

.add-cart-btn {
  background-color: rgba(225, 29, 72, 0.12);
  color: var(--brand-hover);
  border: 1px solid rgba(225, 29, 72, 0.25);
  padding: 8px 16px;
  border-radius: var(--radius-sm);
  font-weight: 600;
  font-size: 13px;
  cursor: pointer;
  transition: all 0.2s ease;
}

.add-cart-btn:hover {
  background-color: var(--brand-color);
  color: #fff;
  border-color: var(--brand-color);
}

/* --- Newsletter Banner with Background Image --- */
.newsletter-banner {
  margin-bottom: 80px;
  padding: 56px 32px;
  border-radius: var(--radius-lg);
  position: relative;
  overflow: hidden;
  background: linear-gradient(135deg, rgba(19, 27, 46, 0.95) 0%, rgba(11, 15, 23, 0.8) 100%),
              url('https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=1600&q=80') center/cover no-repeat;
  border: 1px solid var(--border-color);
  text-align: center;
}

.newsletter-content {
  max-width: 580px;
  margin: 0 auto;
}

.newsletter-content h2 {
  font-size: 32px;
  font-weight: 800;
  color: #fff;
  margin-bottom: 12px;
}

.newsletter-content p {
  color: var(--text-secondary);
  margin-bottom: 28px;
}

.newsletter-form {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
}

.newsletter-form input {
  flex: 1 1 280px;
  padding: 14px 18px;
  border-radius: var(--radius-md);
  border: 1px solid var(--border-light);
  background-color: rgba(11, 15, 23, 0.8);
  color: #fff;
  font-size: 15px;
  outline: none;
}

.newsletter-form input:focus {
  border-color: var(--brand-color);
}

.newsletter-form button {
  background-color: var(--brand-color);
  color: #fff;
  border: none;
  padding: 14px 28px;
  border-radius: var(--radius-md);
  font-weight: 700;
  cursor: pointer;
  transition: background-color 0.2s;
}

.newsletter-form button:hover {
  background-color: var(--brand-hover);
}

/* --- Footer --- */
.main-footer {
  background-color: #070a10;
  color: var(--text-secondary);
  padding: 64px 0 32px;
  border-top: 1px solid var(--border-color);
}

.footer-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 48px;
  margin-bottom: 48px;
}

.footer-brand {
  flex: 2 1 300px;
}

.footer-brand .logo {
  color: #fff;
  margin-bottom: 16px;
}

.footer-brand p {
  max-width: 320px;
  font-size: 14px;
}

.footer-column {
  flex: 1 1 180px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.footer-column h4 {
  color: #fff;
  font-size: 15px;
  font-weight: 700;
  margin-bottom: 4px;
}

.footer-column a {
  color: var(--text-secondary);
  text-decoration: none;
  font-size: 14px;
  transition: color 0.2s;
}

.footer-column a:hover {
  color: #fff;
}

.trust-text {
  font-size: 14px;
  line-height: 1.6;
}

.footer-bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-top: 1px solid var(--border-color);
  padding-top: 24px;
  font-size: 13px;
  flex-wrap: wrap;
  gap: 16px;
}

.footer-legal {
  display: flex;
  gap: 24px;
}

.footer-legal a {
  color: var(--text-secondary);
  text-decoration: none;
}

.footer-legal a:hover {
  color: #fff;
}

/* --- Responsive Adjustments --- */
@media (max-width: 768px) {
  .hero-glass-card {
    padding: 28px;
  }

  .hero-glass-card h1 {
    font-size: 32px;
  }

  .header-flex {
    flex-direction: column;
    height: auto;
    padding: 16px 0;
    gap: 16px;
  }

  .nav-links {
    gap: 16px;
  }

  .categories-section {
    margin-top: 20px;
  }
}

```

## OUTPUT
![Output]<img width="1907" height="1038" alt="image" src="https://github.com/user-attachments/assets/18a0bc84-8f5a-4c7c-9584-872c039d41ef" />

![Output]<img width="1901" height="1008" alt="image" src="https://github.com/user-attachments/assets/7281f251-f7cf-416d-9997-091c20053ad5" />

![Output]<img width="1918" height="1008" alt="image" src="https://github.com/user-attachments/assets/8f4234b1-4260-4f43-9f43-ad1313befd62" />
## RESULT
The program for creating Commercial Website using HTML and CSS is executed successfully.




## RESULT
The program for creating commercial website using CSS Flexbox is executed successfully.
