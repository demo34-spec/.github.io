# .github.io
 flavorfull restaurant
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Savory Taste Restaurant</title>
    <meta name="description" content="Welcome to our fancy restaurant Where Taste meet joy">
    <link rel="stylesheet" href="Style4.css">
    <link rel="icon" href="img/logo(1).webp" type="image/x-icon">
</head>
<body>
    <header class="header">
        <nav class="navbar">
            <div class="container">
                <ul class="nav-list">
                    <li><a href="#home" class="nav-link">Home</a></li>
                    <li><a href="#menu" class="nav-link">Menu</a></li>
                    <li><a href="#about" class="nav-link">About Us</a></li>
                    <li><a href="#contact" class="nav-link">Contact</a></li>
                </ul>
            </div>
        </nav>

        <div class="hero">
            <h1 class="hero-title">Welcome everyone</h1>
            <img src="img/food.jpg" width="1000" height="600" alt="Delicious Food" class="hero-image">
        </div>
    </header>

    <section class="welcome-section">
        <div class="container">
            <p class="welcome-text"><strong>Welcome To Savory Taste</strong> where everything feels tasty with just a tongue touch. We wish you the most flavorful tasty sweets and cakes or dessert ever you won't regret that ever. Please feel free to enjoy within our table and to be at ease we are here to make you live a savourous life at our fancy restaurant.</p>
        </div>
    </section>

    <main class="menu-section">
        <div class="container">
            <h2 class="section-title">Our Menu</h2>

            <div class="menu-categories">
                <div class="category-card">
                    <section id="menu" class="menu-section">
                    <h3 class="category-title">Desserts</h3>
                    <ul class="menu-list">
                        <li><a href="menu.index.html" class="menu-link">Ice Creams</a></li>
                        <li><a href="menu.index2.html" class="menu-link">Cake Menu</a></li>
                        <li><a href="menu.index3.html" class="menu-link">Candy Sweets for Kids</a></li>
                        <li><a href="menu.index4.html" class="menu-link">Apple Candy</a></li>
                    </ul>
                </div>

                <div class="category-card">
                    <h3 class="category-title">Drinks</h3>
                    <ul class="menu-list">
                        <li><a href="Drink Menu.html" class="menu-link">View Drink Menu</a></li>
                    </ul>
                </div>
            </div>
        </div>
    </main>

    <footer class="footer">
        <div class="container">
            <section id="about" class="about-section">
                <h3 class="section-title">About Us</h3>
                <p class="about-text">Founded in 2009 this restaurant Savory Taste was founded by Mr John lee wang through his vision of offering a special Taste of passion to everyone. He wanted people to be confident tasting his Artworks as a kitchen 5 stars chief by dedicating his life to cooking masterpieces to anyone without exception.</p>
            </section>

            <section class="chef-section">
                <figure class="chef-figure">
                    <a href="img/chef.png"> 
                        <img src="img/chef.png" width="500" height="600" alt="Chief John lee wang" class="chef-image">
                    </a>
                    <figcaption class="chef-caption">
                        <h4>Our Chief</h4>
                        <p>Chef John Lee Wang</p>
                    </figcaption>
                </figure>
            </section>

            <div class="footer-bottom">
                <p>&copy; 2009-2026 Savory Taste Restaurant. All rights reserved.</p>
            </div>
        </div>
        <section id="contact" class="contact-section">
        <div class="container">
            <h2 class="section-title">Contact Us</h2>
            <p class="contact-intro">If you have any questions or need further information, please feel free to reach out to us!</p>
            <form action="submit_contact.html" method="post">
                <label for="name">Name:</label>
                <input type="text" id="name" name="name" required>

                <label for="email">Email:</label>
                <input type="email" id="email" name="email" required>

                <label for="message">Message:</label>
                <textarea id="message" name="message" rows="4" cols="50" required></textarea>
                
                <input type="submit" value="Submit">
            </form>
        </div>
    </section>
</footer>
    /* ================================================
   CSS STYLESHEET - SAVORY TASTE RESTAURANT
   ================================================ */

/* ================================================
   1. RESET & BASE STYLES
   ================================================ */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  font-size: 16px;
  scroll-behavior: smooth;
}

body {
  font-family: 'Georgia', 'Garamond', serif;
  line-height: 1.8;
  color: #2c3e50;
  background-color: #faf8f3;
  letter-spacing: 0.3px;
}

/* ================================================
   2. TYPOGRAPHY
   ================================================ */
h1, h2, h3, h4, h5, h6 {
  margin-bottom: 1rem;
  font-weight: 600;
  line-height: 1.2;
  color: #1a1a1a;
  font-family: 'Georgia', 'Garamond', serif;
  letter-spacing: 1px;
}

h1 {
  font-size: 3.5rem;
  font-weight: 700;
  color: #d35400;
  text-transform: capitalize;
}

h2 {
  font-size: 2.5rem;
  color: #2c3e50;
  position: relative;
  padding-bottom: 1rem;
}

h2::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 80px;
  height: 2px;
  background: linear-gradient(90deg, #d35400, #e67e22);
}

h3 {
  font-size: 1.8rem;
  color: #d35400;
  font-weight: 600;
}

h4 {
  font-size: 1.3rem;
  color: #2c3e50;
}

p {
  margin-bottom: 1rem;
  color: #555;
}

a {
  color: #d35400;
  text-decoration: none;
  transition: color 0.3s ease, transform 0.3s ease;
}

a:hover {
  color: #c0392b;
  transform: translateX(5px);
}

/* ================================================
   3. LAYOUT & CONTAINERS
   ================================================ */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
}

.row {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

.col {
  flex: 1;
  min-width: 250px;
}

/* ================================================
   4. HEADER & NAVIGATION
   ================================================ */
.header {
  width: 100%;
  background-color: #fff;
}

.navbar {
  background: linear-gradient(135deg, #1a1a1a 0%, #2c3e50 100%);
  padding: 1rem 0;
  position: sticky;
  top: 0;
  z-index: 1000;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
}

.nav-list {
  list-style: none;
  display: flex;
  gap: 2rem;
  justify-content: center;
  flex-wrap: wrap;
}

.nav-link {
  color: white;
  font-weight: 500;
  font-size: 1.1rem;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  transition: all 0.3s ease;
}

.nav-link:hover {
  background-color: #d35400;
  color: white;
  transform: translateY(-2px);
}

/* ================================================
   5. HERO SECTION
   ================================================ */
.hero {
  text-align: center;
  padding: 3rem 1rem;
  background: linear-gradient(180deg, #fff 0%, #f8f9fa 100%);
}

.hero-title {
  font-size: 3.5rem;
  margin-bottom: 2rem;
  color: #d35400;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
  font-family: 'Georgia', 'Garamond', serif;
  font-style: italic;
  letter-spacing: 2px;
  font-weight: 700;
}

.hero-image {
  width: 100%;
  max-width: 900px;
  height: auto;
  border-radius: 10px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
  transition: transform 0.3s ease, filter 0.3s ease;
  border: 8px solid;
  border-image: linear-gradient(45deg, #d35400, #e67e22, #c0392b, #8e44ad, #3498db) 1;
  position: relative;
  overflow: hidden;
}

.hero-image::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(
    135deg,
    rgba(211, 84, 0, 0.1) 0%,
    rgba(230, 126, 34, 0.1) 25%,
    rgba(192, 57, 43, 0.1) 50%,
    rgba(142, 68, 173, 0.1) 75%,
    rgba(52, 152, 219, 0.1) 100%
  );
  opacity: 0;
  transition: opacity 0.3s ease;
  pointer-events: none;
}

.hero-image:hover {
  transform: scale(1.02);
  filter: brightness(1.15) saturate(1.2);
}

.hero-image:hover::before {
  opacity: 1;
}

.hero {
  text-align: center;
  padding: 3rem 1rem;
  background: linear-gradient(180deg, #fff 0%, #f8f9fa 100%);
  position: relative;
  overflow: hidden;
}

.hero::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 5px;
  background: linear-gradient(90deg, #d35400, #e67e22, #c0392b, #8e44ad, #3498db, #27ae60);
  animation: colorShift 6s ease-in-out infinite;
}

@keyframes colorShift {
  0%, 100% {
    background: linear-gradient(90deg, #d35400, #e67e22, #c0392b, #8e44ad, #3498db, #27ae60);
  }
  50% {
    background: linear-gradient(90deg, #3498db, #8e44ad, #c0392b, #e67e22, #d35400, #27ae60);
  }
}

/* ================================================
   6. WELCOME SECTION
   ================================================ */
.welcome-section {
  padding: 3rem 1rem;
  background-color: #fff;
  margin: 2rem 0;
}

.welcome-text {
  font-size: 1.2rem;
  line-height: 2;
  color: #5297dc;
  max-width: 900px;
  margin: 0 auto;
  text-align: center;
  padding: 2rem;
  background: linear-gradient(135deg, #fff9f0 0%, #fff 100%);
  border-left: 6px solid #d35400;
  border-right: 6px solid #e67e22;
  border-radius: 8px;
  box-shadow: 0 8px 25px rgba(211, 84, 0, 0.1);
  font-style: normal;
  letter-spacing: 0.5px;
}

.welcome-text strong {
  color: #d35400;
  font-size: 1.3rem;
  text-transform: uppercase;
  letter-spacing: 1px;
}

/* ================================================
   7. MENU SECTION
   ================================================ */
.menu-section {
  padding: 4rem 1rem;
  background-color: #f8f9fa;
  box-shadow: #8e44ad;
}

.section-title {
  text-align: center;
  font-size: 3rem;
  margin-bottom: 3rem;
  color: #1a1a1a;
  position: relative;
  padding-bottom: 1.5rem;
  font-family: 'Georgia', 'Garamond', serif;
  font-weight: 700;
  letter-spacing: 1px;
}

.section-title::before {
  content: '✦';
  display: block;
  font-size: 1.5rem;
  color: #d35400;
  margin-bottom: 0.5rem;
}

.section-title::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 120px;
  height: 3px;
  background: linear-gradient(90deg, transparent, #d35400, #e67e22, transparent);
  border-radius: 2px;
}

.menu-categories {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
  margin-top: 2rem;
}

.category-card {
  background: linear-gradient(135deg, #fff 0%, #faf8f3 100%);
  padding: 2.5rem;
  border-radius: 12px;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.08);
  transition: transform 0.4s ease, box-shadow 0.4s ease;
  border-top: 5px solid #d35400;
  position: relative;
  overflow: hidden;
}

.category-card::before {
  content: '';
  position: absolute;
  top: 0;
  right: 0;
  width: 0;
  height: 0;
  border-style: solid;
  border-width: 0 100px 100px 0;
  border-color: transparent #e67e22 transparent transparent;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.category-card:hover {
  transform: translateY(-15px);
  box-shadow: 0 20px 40px rgba(211, 84, 0, 0.2);
}

.category-card:hover::before {
  opacity: 0.1;
}

.category-title {
  color: #d35400;
  margin-bottom: 1.5rem;
  font-size: 2rem;
  border-bottom: 3px solid #d35400;
  padding-bottom: 0.8rem;
  font-family: 'Georgia', 'Garamond', serif;
  letter-spacing: 1px;
  position: relative;
  padding-left: 1rem;
}

.category-title::before {
  content: '★';
  position: absolute;
  left: 0;
  color: #e67e22;
}

.menu-list {
  list-style-type: style button;
}

.menu-list li {
  padding: 1rem 0;
  border-bottom: 1px dotted #d35400;
  transition: padding-left 0.3s ease, color 0.3s ease;
  font-size: 1.05rem;
}

.menu-list li:hover {
  padding-left: 0.8rem;
  color: #d35400;
}

.menu-list li:last-child {
  border-bottom: black;
}

.menu-link {
  color: #d35100;
  font-weight: 500;
  font-size: 1.05rem;
  list-style: square;
  list-style-type: button;
}

.menu-link:hover {
  color: #c0392b;
  text-decoration: underline;
}

.menu-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: #333;
}

.price {
  background: linear-gradient(135deg, #d35400 0%, #e67e22 100%);
  color: white;
  padding: 0.4rem 1rem;
  border-radius: 25px;
  font-weight: 700;
  font-size: 1rem;
  box-shadow: 0 4px 10px rgba(211, 84, 0, 0.3);
  letter-spacing: 0.5px;
}

/* ================================================
   8. FOOTER
   ================================================ */
.footer {
  background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);
  color: white;
  padding: 4rem 1rem 2rem;
  margin-top: 3rem;
}

.about-section {
  margin-bottom: 3rem;
}

.about-section .section-title {
  color: white;
}

.about-section .section-title::after {
  background: linear-gradient(90deg, #d35400, #e67e22);
}

.about-text {
  font-size: 1.15rem;
  line-height: 2;
  color: #ecf0f1;
  max-width: 900px;
  margin: 0 auto 2rem;
  font-style: normal;
  letter-spacing: 0.5px;
}

.chef-section {
  text-align: center;
  margin-bottom: 2rem;
}

.chef-figure {
  margin: 0;
}

.chef-image {
  max-width: 100%;
  height: auto;
  width: 300px;
  height: 300px;
  object-fit: cover;
  border-radius: 50%;
  border: 5px solid #d35400;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
  transition: transform 0.3s ease;
}

.chef-image:hover {
  transform: scale(1.05);
}

.chef-caption {
  margin-top: 1.5rem;
}

.chef-caption h4 {
  color: #d35400;
  font-size: 1.5rem;
  font-family: 'Georgia', 'Garamond', serif;
  letter-spacing: 6cm;
  margin-bottom: 0.5rem;
  font-weight: 700;
}

.chef-caption p {
  color: #ecf0f1;
  margin-bottom: 0;
  font-size: 1.1rem;
  font-style: italic;
}

.footer-bottom {
  text-align: center;
  padding-top: 2rem;
  border-top: 2px solid rgba(211, 84, 0, 0.4);
  color: #bdc3c7;
  font-size: 0.95rem;
  letter-spacing: 0.5px;
}

/* ================================================
   9. BUTTONS & INTERACTIVE ELEMENTS
   ================================================ */
button, .btn {
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1rem;
  transition: all 0.3s ease;
  font-weight: 600;
}

.btn-primary {
  background-color: #d35400;
  color: white;
}

.btn-primary:hover {
  background-color: #c0392b;
  transform: scale(1.05);
}

.btn-secondary {
  background-color: #34495e;
  color: white;
}

.btn-secondary:hover {
  background-color: #2c3e50;
}

/* ================================================
   10. FORMS
   ================================================ */
form {
  margin: 2rem 0;
  max-width: 600px;
}

input, textarea, select {
  width: 100%;
  padding: 0.75rem;
  margin-bottom: 1rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-family: inherit;
  font-size: 1rem;
  transition: border-color 0.3s ease, box-shadow 0.3s ease;
}

input:focus, textarea:focus, select:focus {
  outline: none;
  border-color: #d35400;
  box-shadow: 0 0 5px rgba(211, 84, 0, 0.3);
}

label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 500;
  color: #2c3e50;
}

/* ================================================
   11. IMAGES & MEDIA
   ================================================ */
img {
  max-width: 100%;
  height: auto;
  display: block;
}

/* ================================================
   12. UTILITY CLASSES
   ================================================ */
.text-center {
  text-align: center;
}

.text-right {
  text-align: right;
}

.text-left {
  text-align: left;
}

.text-muted {
  color: #7f8c8d;
}

.mb-1 { margin-bottom: 1rem; }
.mb-2 { margin-bottom: 2rem; }
.mb-3 { margin-bottom: 3rem; }

.mt-1 { margin-top: 1rem; }
.mt-2 { margin-top: 2rem; }
.mt-3 { margin-top: 3rem; }

.p-1 { padding: 1rem; }
.p-2 { padding: 2rem; }
.p-3 { padding: 3rem; }

/* ================================================
   13. RESPONSIVE DESIGN
   ================================================ */
@media (max-width: 768px) {
  h1 {
    font-size: 2rem;
    font-style: var(#34495e);
  }

  h2 {
    font-size: 1.5rem;
    font-style: var(#333);
  }

  .hero-title {
    font-size: 2rem;
    border-style: var(#d35100);
  }

  .col {
    min-width: 100%;
  }

  .nav-list {
    flex-direction: column;
    gap: 0.5rem;
    align-items: center;
  }

  .nav-link {
    width: 100%;
    text-align: center;
  }

  .menu-categories {
    grid-template-columns: 1fr;
  }

  .section-title {
    font-size: 1.8rem;
  }
}

@media (max-width: 480px) {
  html {
    font-size: 14px;
  }

  .container {
    padding: 0 0.5rem;
  }

  .hero-title {
    font-size: 1.5rem;
  }

  .hero-image {
    border-radius: 5px;
  }

  .menu-list li {
    font-size: 0.95rem;
  }

  .chef-image {
    width: 200px;
    height: 200px;
  }
}

/* ================================================
   14. CUSTOM STYLES & ANIMATIONS
   ================================================ */
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.category-card {
  animation: fadeIn 0.6s ease-in-out;
}

/* Smooth transitions */
* {
  transition: background-color 0.3s ease, color 0.3s ease;
}


    

</body>
</html>
