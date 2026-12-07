<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Portfolio | Frontend &amp; Web Projects</title>
  <style type="text/css" media="all">
    /* Base page styling */
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background-color: #f4f4f6;
  color: #222222;
}

/* Top navigation bar */
.top-bar {
  background-color: #141414;
  color: #ffffff;
  padding: 20px;
  text-align: center;
  border-bottom: 2px solid #d4af37;
}

.top-bar h1 {
  margin: 0;
  color: #d4af37;
  font-size: 24px;
  letter-spacing: 3px;
}

.menu {
  margin-top: 12px;
}

.menu a {
  color: #eeeeee;
  text-decoration: none;
  margin: 0 12px;
  font-size: 14px;
}

.menu a:hover {
  color: #d4af37;
}

/* Top intro banner */
.hero-box {
  background-color: #1a1a1a;
  color: #ffffff;
  text-align: center;
  padding: 65px 20px;
  border-bottom: 1px solid #333333;
}

.small-label {
  color: #d4af37;
  font-size: 12px;
  letter-spacing: 2px;
  margin-top: 0;
  margin-bottom: 10px;
}

.hero-box h2 {
  margin: 0 auto 12px auto;
  max-width: 650px;
  font-size: 32px;
}

.hero-text {
  margin: 0 auto 25px auto;
  max-width: 550px;
  color: #cccccc;
  font-size: 15px;
  line-height: 1.5;
}

.btn {
  display: inline-block;
  background-color: #d4af37;
  color: #111111;
  text-decoration: none;
  font-weight: bold;
  font-size: 14px;
  padding: 12px 24px;
  border-radius: 4px;
}

.btn:hover {
  background-color: #c29d2c;
}

/* Main content sections */
.section-box {
  max-width: 750px;
  margin: 40px auto;
  padding: 0 20px;
}

.section-box h3 {
  color: #111111;
  font-size: 24px;
  margin-bottom: 18px;
  border-bottom: 2px solid #d4af37;
  padding-bottom: 6px;
}

.card {
  background-color: #ffffff;
  border: 1px solid #dddddd;
  border-left: 4px solid #d4af37;
  padding: 18px 20px;
  margin-bottom: 15px;
  border-radius: 4px;
}

.card h4 {
  margin: 0 0 6px 0;
  font-size: 17px;
  color: #111111;
}

.card p {
  margin: 0 0 8px 0;
  font-size: 14px;
  line-height: 1.5;
  color: #444444;
}

.card p:last-child {
  margin-bottom: 0;
}

/* Footer bar */
.bottom-bar {
  background-color: #141414;
  color: #999999;
  text-align: center;
  padding: 18px;
  margin-top: 40px;
  font-size: 13px;
}

  </style>
</head>
<body>

  <div class="top-bar">
    <h1>MY PORTFOLIO</h1>
    <div class="menu">
      <a href="#about">About</a>
      <a href="#skills">Skills</a>
      <a href="#projects">Projects</a>
      <a href="#contact">Contact</a>
    </div>
  </div>

  <div class="hero-box">
    <p class="small-label">FRONTEND WEB DEVELOPER</p>
    <h2>Clean Websites Built With HTML &amp; CSS</h2>
    <p class="hero-text">
      Computer Science student and SIWES trainee building simple, structured web pages and multi-page layouts.
    </p>
    <a href="#projects" class="btn">View My Projects</a>
  </div>

  <div id="about" class="section-box">
    <h3>About Me</h3>
    <div class="card">
      <p>
        I am a Computer Science student completing my Industrial Training in frontend web development. I focus on writing clean, straightforward HTML and CSS that is easy to read, maintain, and explain.
      </p>
    </div>
  </div>

  <div id="skills" class="section-box">
    <h3>What I Work With</h3>

    <div class="card">
      <h4>HTML5</h4>
      <p>Structuring pages, forms, tables, links, and multi-page navigation.</p>
    </div>

    <div class="card">
      <h4>CSS3</h4>
      <p>Styling colors, typography, spacing, borders, cards, and shared stylesheets.</p>
    </div>

    <div class="card">
      <h4>Git &amp; GitHub</h4>
      <p>Saving project files, tracking changes, and hosting static sites online.</p>
    </div>
  </div>

  <div id="projects" class="section-box">
    <h3>Projects</h3>

    <div class="card">
      <h4>VAULTLINE Escrow Interface</h4>
      <p>
        Multi-page web layout featuring a landing page, light-theme user dashboard with transaction table, and a new deal form sharing one CSS stylesheet.
      </p>
    </div>

    <div class="card">
      <h4>StudyHub Student Portal</h4>
      <p>
        Multi-page student portal layout with login, sign-up, and dashboard views styled with pure HTML and CSS.
      </p>
    </div>

    <div class="card">
      <h4>Practice Web Pages &amp; Mini Games</h4>
      <p>
        Hands-on practice builds created during training to test layouts, forms, and basic browser interactivity.
      </p>
    </div>
  </div>

  <div id="contact" class="section-box">
    <h3>Contact</h3>
    <div class="card">
      <p><strong>GitHub:</strong> github.com/damxzy244</p>
      <p><strong>Email:</strong> damxzy255@gmail.com</p>
      <p><strong>Location:</strong> Nigeria</p>
    </div>
  </div>

  <div class="bottom-bar">
    <p>&copy; 2026 My Portfolio. Built with HTML and CSS.</p>
  </div>

</body>
</html>

