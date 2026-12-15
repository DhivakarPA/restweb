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

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>The Hungry Olive - Home</title>
    <link rel="stylesheet" href="home.css">
</head>
<body>
    <header>
        <nav class="nav">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </nav>
    </header>

    <main class="hero">
        <h1>THE HUNGRY OLIVE</h1>
        <p class="quote">"Every plate tells a story worth sharing.!"</p>
        <p class="subquote">"Where extraordinary cravings meet sensational culinary perfection."</p>
        <p class="desc">A contemporary bistro serving bold, farm-fresh ingredients, succulent grilled delicacies, and irresistible signature dishes straight from our kitchen.</p>
    </main>

    <footer>
        <p>&copy; DHIVAKAR PA - (26019255)</p>
    </footer>
</body>
</html>

Home.css:

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-size: cover;
    background-position: center;
    background-color:grey;
    color: white;
    min-height: 100vh;
}

.nav {
    float: right;
    background-color: white;
    padding: 14px 28px;
    margin: 24px 36px 0 0;
}

.nav a {
    color: black;
    text-decoration: none;
    font-weight: bold;
    font-size: 13px;
    margin: 0 14px;
}

.nav a:hover {
    color: goldenrod;
}

.hero {
    padding: 160px 0 60px 48px;
    max-width: 820px;
}

.hero h1 {
    margin: 0;
    font-size: 56px;
    color: wheat;
}

.quote {
    margin: 8px 0 0 0;
    font-size: 24px;
}

.subquote {
    margin: 24px 0 0 260px;
    font-size: 15px;
    font-style: italic;
}

.desc {
    margin: 12px 0 0 110px;
    font-size: 15px;
    line-height: 1.5;
}

footer {
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    background-color: gainsboro;
    color: black;
    text-align: center;
    padding: 6px 0;
    font-size: 12px;
}

footer p {
    margin: 0;
}

Menu.html:

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>The Hungry Olive - Menu</title>
    <link rel="stylesheet" href="menu.css">
</head>
<body>
    <header>
        <nav class="nav">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </nav>
    </header>

    <main class="menu-page">
        <h1>MENU</h1>

        <div class="cards">
            <div class="card">
                <img src="Screenshot 2026-11-30 140154.png" alt="Pizza">
                <h3>Pizza</h3>
                <p>Rs. 190</p>
            </div>
            <div class="card">
                <img src="Screenshot 2026-11-30 141438.png" alt="Ramen">
                <h3>Ramen</h3>
                <p>Rs. 200</p>
            </div>
            <div class="card">
                <img src="Screenshot 2026-11-30 142629.png" alt="Macrons">
                <h3>Macrons</h3>
                <p>Rs. 150</p>
            </div>
            <div class="card">
                <img src="Screenshot 2026-11-30 152949.png" alt="Mojito">
                <h3>Mojito</h3>
                <p>Rs. 150</p>
            </div>
        </div>
    </main>

    <footer>
        <p>&copy; DHIVAKAR PA - (26019255)</p>
    </footer>
</body>
</html>

Menu.css:

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-size: cover;
    background-position: center;
    background-color: grey;
    min-height: 100vh;
}

.nav {
    float: right;
    background-color: white;
    padding: 14px 28px;
    margin: 24px 36px 0 0;
}

.nav a {
    color: black;
    text-decoration: none;
    font-weight: bold;
    font-size: 13px;
    margin: 0 14px;
}

.nav a:hover {
    color: goldenrod;
}

.menu-page {
    padding: 70px 36px 60px 36px;
}

.menu-page h1 {
    margin: 0 0 24px 12px;
    font-size: 52px;
    color: wheat;
}

.cards {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 16px;
}

.card {
    background-color: linen;
    width: 170px;
    padding: 12px 12px 18px 12px;
    border-radius: 10px;
    text-align: center;
}

.card img {
    width: 100%;
    height: 185px;
    object-fit: cover;
    border-radius: 6px;
}

.card h3 {
    margin: 12px 0 6px 0;
    font-size: 16px;
    color: black;
}

.card p {
    margin: 0;
    font-size: 12px;
    color: dimgray;
    font-style: italic;
}

footer {
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    background-color: gainsboro;
    color: black;
    text-align: center;
    padding: 6px 0;
    font-size: 12px;
}

footer p {
    margin: 0;
}

Admin.html:

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>The Hungry Olive - Admin</title>
    <link rel="stylesheet" href="admin.css">
</head>
<body>
    <header>
        <nav class="nav">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </nav>
    </header>

    <main class="admin-page">
        <h1>ADMINISTRATION TEAM</h1>

        <div class="team-cards">
            <div class="member">
                <img src="dhiva.jpeg" alt="DHIVAKAR PA">
                <h3>DHIVAKAR PA</h3>
                <p>CEO</p>
            </div>

            <div class="member">
                <img src="Screenshot 2026-11-30 161057.png" alt="Arjun">
                <h3>Arjun</h3>
                <p>Executive Chef</p>
            </div>

            <div class="member">
                <img src="Screenshot 2026-11-30 161333.png" alt="Meera">
                <h3>Meera</h3>
                <p>Assistant Chef</p>
            </div>

            <div class="member">
                <img src="Screenshot 2026-11-30 161903.png" alt="Ananya">
                <h3>Ananya</h3>
                <p>Marketing Manager</p>
            </div>
        </div>
    </main>

    <footer>
        <p>&copy; DHIVAKAR PA - (26019255)</p>
    </footer>
</body>
</html>

Admin.css:

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-size: cover;
    background-position: center;
    background-color: grey;
    min-height: 100vh;
}

.nav {
    float: right;
    background-color: white;
    padding: 14px 28px;
    margin: 24px 36px 0 0;
}

.nav a {
    color: black;
    text-decoration: none;
    font-weight: bold;
    font-size: 13px;
    margin: 0 14px;
}

.nav a:hover {
    color: goldenrod;
}

.admin-page {
    padding: 65px 36px 60px 36px;
}

.admin-page h1 {
    margin: 0 0 24px 12px;
    font-size: 50px;
    color: wheat;
}

.team-cards {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 20px;
}

.member {
    background-color: linen;
    width: 215px;
    padding: 22px 14px 26px 14px;
    border-radius: 12px;
    text-align: center;
}

.member img {
    width: 165px;
    height: 165px;
    border-radius: 50%;
    object-fit: cover;
}

.member h3 {
    margin: 16px 0 8px 0;
    font-size: 17px;
    color: black;
}

.member p {
    margin: 0;
    font-size: 13px;
    color: dimgray;
}

footer {
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    background-color: gainsboro;
    color: black;
    text-align: center;
    padding: 6px 0;
    font-size: 12px;
}

footer p {
    margin: 0;
}

Contact.html:

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>The Hungry Olive - Contact</title>
    <link rel="stylesheet" href="contact.css">
</head>
<body>
    <header>
        <nav class="nav">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">TEAM</a>
            <a href="contact.html">CONTACT</a>
        </nav>
    </header>

    <main class="contact-page">
        <h1>CONTACT</h1>

        <div class="box">
            <h2>Visit us at:</h2>
            <p>The Hungry Olive</p>
            <p>42, Cedar Avenue,</p>
            <p>Anna Nagar, Chennai 600040</p>
            <p>India</p>
        </div>

        <div class="box">
            <h2>Phone:</h2>
            <p>+91 8608834587</p>
        </div>

        <div class="box">
            <h2>Email ID:</h2>
            <p>thehungryolive@gmail.com</p>
        </div>
    </main>

    <footer>
        <p>&copy; DHIVAKAR PA - (26019255)</p>
    </footer>
</body>
</html>

Contact.css:

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-image: url("brand-bg.jpg");
    background-size: cover;
    background-position: center;
    background-color: grey;
    color: white;
    min-height: 100vh;
}

.nav {
    float: right;
    background-color: white;
    padding: 14px 28px;
    margin: 24px 36px 0 0;
}

.nav a {
    color: black;
    text-decoration: none;
    font-weight: bold;
    font-size: 13px;
    margin: 0 14px;
}

.nav a:hover {
    color: goldenrod;
}

.contact-page {
    padding: 70px 0 60px 48px;
}

.contact-page h1 {
    margin: 0 0 28px 0;
    font-size: 52px;
    color: wheat;
}

.box {
    margin-bottom: 24px;
}

.box h2 {
    margin: 0 0 8px 0;
    font-size: 22px;
}

.box p {
    margin: 2px 0;
    font-size: 15px;
    line-height: 1.5;
}

footer {
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    background-color: gainsboro;
    color: black;
    text-align: center;
    padding: 6px 0;
    font-size: 12px;
}

footer p {
    margin: 0;
}

```

## OUTPUT:
1.Home:

![alt text](<Screenshot (23).png>)

2.Menu:

![alt text](<Screenshot (24).png>)

3.Admin:

![alt text](<Screenshot (25).png>)

4.Contact:

![alt text](<Screenshot (26).png>)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
