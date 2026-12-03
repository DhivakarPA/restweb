# Ex.05 Complex Problem: Restaurant Website
## Date: 02.11.2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:

```
Home.html:

<html>
<head>
  <title>THE HUNGRY OLIVE - Home</title>
  <link rel="stylesheet" href="home.css" />
</head>
<body>
  <div class="page-wrapper">
    <header class="top-nav">
      <nav>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
      </nav>
    </header>

    <main class="hero-content">
      <h1 class="brand-title">THE HUNGRY OLIVE</h1>
      <h2 class="tagline">"Every plate tells a story worth sharing.!"</h2>
      <p class="quote">"Where extraordinary cravings meet sensational culinary perfection."</p>
      <p class="description">
       A contemporary bistro serving bold, farm-fresh ingredients, succulent grilled delicacies, and irresistible signature dishes straight from our kitchen.
      </p>
    </main>

    <footer class="footer">
      &copy; <i>DHIVAKAR PA</i> - (26019255)
    </footer>
  </div>
</body>
</html>

Home.css:

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: "Segoe UI", Arial, sans-serif;
  color: white;
  background: url('bg.png') no-repeat center center / cover;
  min-height: 100vh;
}

.page-wrapper {
  min-height: 100vh;
  background: rgba(18, 12, 9, 0.30);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

header {
  display: flex;
  justify-content: flex-end;
  padding: 0 40px;
}

nav {
  background-color: white;
  display: flex;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.35);
}

nav a {
  color: #3b2314;
  font-weight: 700;
  font-size: 13px;
  letter-spacing: 0.5px;
  padding: 12px 24px;
  text-decoration: none;
  transition: background-color 0.2s ease;
}

nav a:hover {
  background-color: white;
}

.hero-content {
  padding: 10px 45px 20px;
}

.brand-title {
  font-size: 62px;
  font-weight: 900;
  color: #f6c98e;
  letter-spacing: 2px;
  text-shadow: 2px 3px 6px rgba(0, 0, 0, 0.75);
  line-height: 1.05;
}

.tagline {
  font-size: 30px;
  font-weight: 500;
  margin-top: 6px;
  text-shadow: 1px 2px 4px rgba(0, 0, 0, 0.8);
}

.quote {
  text-align: center;
  font-style: italic;
  font-size: 18px;
  margin-top: 14px;
  text-shadow: 1px 2px 4px rgba(0, 0, 0, 0.85);
}

.description {
  text-align: center;
  font-size: 17px;
  margin-top: 8px;
  margin-bottom: 22px;
  text-shadow: 1px 2px 4px rgba(0, 0, 0, 0.85);
}

.gallery-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 28px;
  max-width: 1180px;
  margin: 0 auto;
}

.gallery-row img {
  width: 100%;
  height: 290px;
  object-fit: cover;
  border: 2px solid rgba(255, 255, 255, 0.25);
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.55);
  border-radius: 10px;
}

footer {
  text-align: center;
  font-size: 12px;
  color: #111111;
  background-color: rgba(255, 255, 255, 0.72);
  padding: 4px 10px;
}

Menu.html:

<html>
<head>
  <title>THE HUNGRY OLIVE - Menu</title>
  <link rel="stylesheet" href="menu.css" />
</head>
<body>
  <div class="page-wrapper">
    <header class="top-nav">
      <nav>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
      </nav>
    </header>

    <main class="menu-section">
      <h1 class="page-heading">MENU</h1>

      <div class="menu-grid">
        <div class="menu-card">
          <img src="Screenshot 2026-11-30 140154.png" alt="Pizza" />
          <h3>Pizza</h3>
          <p>Rs. 190</p>
        </div>

        <div class="menu-card">
          <img src="Screenshot 2026-11-30 140852.png" alt="Pasta" />
          <h3>Pasta</h3>
          <p>Rs. 180</p>
        </div>

        <div class="menu-card">
          <img src="Screenshot 2026-11-30 141438.png" alt="Ramen" />
          <h3>Ramen</h3>
          <p>Rs. 200</p>
        </div>

        <div class="menu-card">
          <img src="Screenshot 2026-11-30 142018.png" alt="Lasagna" />
          <h3>Lasagna</h3>
          <p>Rs. 220</p>
        </div>

        <div class="menu-card">
          <img src="Screenshot 2026-11-30 152949.png" alt="Macrons" />
          <h3>Macrons</h3>
          <p>Rs. 150</p>
        </div>

        <div class="menu-card">
          <img src="Screenshot 2026-11-30 152302.png" alt="Expresso" />
          <h3>Expresso</h3>
          <p>Rs. 80</p>
        </div>

        <div class="menu-card">
          <img src="Screenshot 2026-11-30 142629.png" alt="Mojito" />
          <h3>Mojito</h3>
          <p>Rs. 150</p>
        </div>

        <div class="menu-card">
          <img src="Screenshot 2026-11-30 153327.png" alt="Tiramisu" />
          <h3>Tiramisu</h3>
          <p>Rs. 200</p>
        </div>
      </div>
    </main>

    <footer class="footer">
      &copy;<i>DHIVAKAR PA</i>- (26019255)
    </footer>
  </div>
</body>
</html>

Menu.css:

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: "Segoe UI", Arial, sans-serif;
  background: url("Screenshot 2026-11-30 153809.png") no-repeat center center / cover;
  min-height: 100vh;
}

.page-wrapper {
  min-height: 100vh;
  background: rgba(18, 12, 9, 0.58);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

header {
  display: flex;
  justify-content: flex-end;
  padding: 0 40px;
}

nav 
{
  background-color: #f4f7f8;
  display: flex;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.35);
}

nav a 
{
  color: #3b2314;
  font-weight: 700;
  font-size: 13px;
  letter-spacing: 0.5px;
  padding: 12px 24px;
  text-decoration: none;
  transition: background-color 0.2s ease;
}

 nav a:hover 
{
  background-color: #e8ded5;
}

.menu-section {
  padding: 10px 24px 30px;
}

.page-heading {
  font-size: 62px;
  font-weight: 900;
  color: #f6c98e;
  letter-spacing: 2px;
  text-shadow: 2px 3px 6px rgba(0, 0, 0, 0.75);
  margin-left: 16px;
  margin-bottom: 24px;
}

.menu-grid {
  display: grid;
  grid-template-columns: repeat(8, 1fr);
  gap: 14px;
  max-width: 1340px;
  margin: 0 auto;
}

.menu-card {
  background-color: #faf4eb;
  border-radius: 10px;
  padding: 14px 10px 18px;
  text-align: center;
  box-shadow: 0 6px 14px rgba(0, 0, 0, 0.45);
  display: flex;
  flex-direction: column;
  align-items: center;
}

.menu-card img {
  width: 100%;
  height: 165px;
  object-fit: cover;
  border-radius: 8px;
  margin-bottom: 16px;
}

.menu-card h3 {
  font-size: 17px;
  font-weight: 700;
  color: #23150c;
  margin-bottom: 10px;
}

.menu-card p {
  font-size: 13px;
  color: #4a3525;
}

footer {
  text-align: center;
  font-size: 12px;
  color: #111111;
  background-color: rgba(255, 255, 255, 0.72);
  padding: 4px 10px;
}

@media (max-width: 1100px) {
  .menu-grid {
    grid-template-columns: repeat(4, 1fr);
  }
}

@media (max-width: 600px) {
  .menu-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

Admin.html:

<html>
<head>
  <title>THE HUNGRY OLIVE - Admin</title>
  <link rel="stylesheet" href="admin.css" />
</head>
<body>
  <div class="page-wrapper">
    <header>
      <nav>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
      </nav>
    </header>

    <main class="admin-section">
      <h1 class="page-heading">ADMINISTRATION TEAM</h1>

      <div class="team-grid">
        <div class="team-card">
          <img src="dhiva.jpeg" alt="DHIVAKAR PA" />
          <h3>DHIVAKAR PA</h3>
          <p>CEO</p>
        </div>

        <div class="team-card">
          <img src="Screenshot 2026-11-30 161903.png" alt="Arjun" />
          <h3>Arjun</h3>
          <p>HR Manager</p>
        </div>

        <div class="team-card">
          <img src="WhatsApp Image 2026-11-30 at 7.07.03 PM.jpeg" alt="Meera" />
          <h3>Meera</h3>
          <p>Marketing Manager</p>
        </div>

        <div class="team-card">
          <img src="Screenshot 2026-11-30 161057.png" alt="Karthik" />
          <h3>Karthik</h3>
          <p>Executive Chef</p>
        </div>

        <div class="team-card">
          <img src="Screenshot 2026-11-30 161333.png" alt="Ananya" />
          <h3>Ananya</h3>
          <p>Assistant Chef</p>
        </div>

        <div class="team-card">
          <img src="Screenshot 2026-11-30 162258.png" alt="Rohan" />
          <h3>Rohan</h3>
          <p>Customer Service Manager</p>
        </div>
      </div>
    </main>

    <footer>
      &copy; <i>DHIVAKAR PA</i>(26019255)
    </footer>
  </div>
</body>
</html>

Admin.css:

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: "Segoe UI", Arial, sans-serif;
  background : url("Screenshot 2026-11-30 191637.png") no-repeat center center / cover;
  min-height: 100vh;
}

.page-wrapper {
  min-height: 100vh;
  background: rgba(18, 12, 9, 0.58);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

header {
  display: flex;
  justify-content: flex-end;
  padding: 0 40px;
}

header nav {
  background-color: #f4f7f8;
  display: flex;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.35);
}

header nav a {
  color: #3b2314;
  font-weight: 700;
  font-size: 13px;
  letter-spacing: 0.5px;
  padding: 12px 24px;
  text-decoration: none;
  transition: background-color 0.2s ease;
}

header nav a:hover {
  background-color: #e8ded5;
}

.admin-section {
  padding: 10px 30px 30px;
}

.page-heading {
  font-size: 62px;
  font-weight: 900;
  color: #f6c98e;
  letter-spacing: 2px;
  text-shadow: 2px 3px 6px rgba(0, 0, 0, 0.75);
  margin-left: 10px;
  margin-bottom: 24px;
}

.team-grid {
  display: grid;
  grid-template-columns: repeat(6, 1fr);
  gap: 18px;
  max-width: 1320px;
  margin: 0 auto;
}

.team-card {
  background-color: #faf4eb;
  border-radius: 10px;
  padding: 18px 12px 22px;
  text-align: center;
  box-shadow: 0 6px 14px rgba(0, 0, 0, 0.45);
  display: flex;
  flex-direction: column;
  align-items: center;
}

.team-card img {
  width: 165px;
  height: 165px;
  border-radius: 50%;
  object-fit: cover;
  object-position: top;
  margin-bottom: 20px;
}

.team-card h3 {
  font-size: 18px;
  font-weight: 700;
  color: #23150c;
  margin-bottom: 12px;
}

.team-card p {
  font-size: 13px;
  color: #4a3525;
}

footer {
  text-align: center;
  font-size: 12px;
  color: #111111;
  background-color: rgba(255, 255, 255, 0.72);
  padding: 4px 10px;
}

@media (max-width: 1150px) {
  .team-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (max-width: 650px) {
  .team-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

Contact.html:

<html>
<head>
  <title>THE HUNGRY OLIVE- Contact</title>
  <link rel="stylesheet" href="contact.css" />
</head>
<body>
  <div class="page-wrapper">
    <header class="top-nav">
      <nav>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="team.html">TEAM</a>
        <a href="contact.html">CONTACT</a>
      </nav>
    </header>

    <main class="contact-section">
      <h1 class="page-heading">CONTACT</h1>

      <div class="contact-block">
        <h2>Visit us at:</h2>
        <p>
          The Hungry Olive<br />
          42, Cedar Avenue,<br />
          Anna Nagar, Chennai 600040<br />
          India
        </p>
      </div>

      <div class="contact-block">
        <h2>Phone:</h2>
        <p>+91 8608834587</p>
      </div>

      <div class="contact-block">
        <h2>Email ID:</h2>
        <p>thehungryolive@gmail.com</p>
      </div>
    </main>

    <footer class="footer">
      &copy; <i>DHIVAKAR PA</i> (26019255)
    </footer>
  </div>
</body>
</html>

Contact.css:

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: "Segoe UI", Arial, sans-serif;
  color: #ffffff;
  background: url("Screenshot 2026-11-30 195117.png") no-repeat center center / cover;
  min-height: 100vh;
}

.page-wrapper {
  min-height: 100vh;
  background: rgba(18, 12, 9, 0.58);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

header {
  display: flex;
  justify-content: flex-end;
  padding: 0 40px;
}

nav {
  background-color: #f4f7f8;
  display: flex;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.35);
}

nav a {
  color: #3b2314;
  font-weight: 700;
  font-size: 13px;
  letter-spacing: 0.5px;
  padding: 12px 24px;
  text-decoration: none;
  transition: background-color 0.2s ease;
}

nav a:hover {
  background-color: #e8ded5;
}

.contact-section {
  padding: 10px 45px 40px;
}

.page-heading {
  font-size: 62px;
  font-weight: 900;
  color: #f6c98e;
  letter-spacing: 2px;
  text-shadow: 2px 3px 6px rgba(0, 0, 0, 0.75);
  margin-bottom: 36px;
}

.contact-block {
  margin-bottom: 28px;
}

.contact-block h2 {
  font-size: 26px;
  font-weight: 700;
  margin-bottom: 10px;
  text-shadow: 1px 2px 4px rgba(0, 0, 0, 0.8);
}

.contact-block p {
  font-size: 15px;
  line-height: 1.45;
  text-shadow: 1px 2px 4px rgba(0, 0, 0, 0.85);
}

footer {
  text-align: center;
  font-size: 12px;
  color: #111111;
  background-color: rgba(255, 255, 255, 0.72);
  padding: 4px 10px;
}

```

## OUTPUT:
1.Home:

![alt text](image.png)

2.Menu:

![alt text](image-1.png)

3.Admin:

![alt text](image-2.png)

4.Contact:

![alt text](image-3.png)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
