# Ex.05 Complex Problem: Restaurant Website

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

### `index.html`
```
html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Little Lemon Cafe | Home</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="container">
    <header class="site-header">
      <a class="brand" href="index.html">🍋 LITTLE LEMON</a>
      <nav class="main-nav">
        <a class="active" href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
      </nav>
    </header>

    <main>
      <section class="hero">
        <p class="tag">Fresh coffee &amp; warm bakes</p>
        <h1>Fresh flavours.<br>Good company.</h1>
        <p>Handcrafted coffee, fresh pastries, and a cozy table waiting just for you.</p>
        <a class="btn" href="menu.html">Explore our menu &rarr;</a>
      </section>

      <section class="cards-grid">
        <div class="card">
          <img src="coffee images.jpg" alt="Freshly brewed latte coffee">
          <div class="card-body">
            <p class="tag">Cafe favourites</p>
            <h2>Our cafe menu</h2>
            <p>Freshly brewed coffee, spiced tea, warm croissants, pancakes, and cakes.</p>
            <a class="text-link" href="menu.html">See the menu &rarr;</a>
          </div>
        </div>

        <div class="card">
          <img src="fwad images2.jpg" alt="Sunlit cafe seating area">
          <div class="card-body">
            <p class="tag">Make it a moment</p>
            <h2>Book a table</h2>
            <p>Bring your favourite people and relax in our cozy outdoor seating area.</p>
            <a class="text-link" href="contact.html">Get in touch &rarr;</a>
          </div>
        </div>

        <div class="card">
          <img src="fwad image.jpg" alt="Little Lemon cafe interior">
          <div class="card-body">
            <p class="tag">Come by today</p>
            <h2>Opening hours</h2>
            <p>Drop in for your morning coffee or an evening treat.</p>
            <ul class="hours-list">
              <li><span>Mon - Fri</span><span>8 am - 10 pm</span></li>
              <li><span>Saturday</span><span>8 am - 11 pm</span></li>
              <li><span>Sunday</span><span>9 am - 9 pm</span></li>
            </ul>
          </div>
        </div>
      </section>
    </main>

    <footer class="site-footer">
      <p>Designed &amp; developed by <strong>Dineesh A</strong> | Reg. No. 26015651</p>
    </footer>
  </div>
</body>
</html>


### `menu.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Little Lemon Cafe | Menu</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="container">
    <header class="site-header">
      <a class="brand" href="index.html">🍋 LITTLE LEMON</a>
      <nav class="main-nav">
        <a href="index.html">Home</a>
        <a class="active" href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
      </nav>
    </header>

    <main>
      <div class="page-heading">
        <p class="tag">From our cafe bar</p>
        <h1>A menu made for sharing.</h1>
        <p>Freshly brewed drinks and warm baked treats made daily.</p>
      </div>

      <section class="menu-section">
        <h2>Coffee &amp; Tea</h2>
        <div class="menu-grid">
          <div class="menu-card">
            <img src="coffee images.jpg" alt="Signature Latte">
            <div class="menu-card-body">
              <div class="menu-item">
                <h3>Signature Latte</h3>
                <span class="price">₹180</span>
              </div>
              <p>Smooth espresso with steamed milk and classic latte art.</p>
            </div>
          </div>

          <div class="menu-card">
            <img src="tea images.jpg" alt="Masala Chai">
            <div class="menu-card-body">
              <div class="menu-item">
                <h3>Masala Chai</h3>
                <span class="price">₹120</span>
              </div>
              <p>Warm spiced milk tea brewed fresh with cardamom and ginger.</p>
            </div>
          </div>
        </div>
      </section>

      <section class="menu-section">
        <h2>Bakery &amp; Desserts</h2>
        <div class="menu-grid">
          <div class="menu-card">
            <img src="croissants image.jpg" alt="Butter Croissant">
            <div class="menu-card-body">
              <div class="menu-item">
                <h3>Butter Croissant</h3>
                <span class="price">₹160</span>
              </div>
              <p>Flaky, golden baked pastry served warm from the oven.</p>
            </div>
          </div>

          <div class="menu-card">
            <img src="cookies images.jpg" alt="Chocolate Chip Cookies">
            <div class="menu-card-body">
              <div class="menu-item">
                <h3>Chocolate Chip Cookies</h3>
                <span class="price">₹140</span>
              </div>
              <p>Soft dark chocolate cookies loaded with rich chocolate chips.</p>
            </div>
          </div>

          <div class="menu-card">
            <img src="pancakes images.jpg" alt="Classic Pancakes">
            <div class="menu-card-body">
              <div class="menu-item">
                <h3>Classic Pancakes</h3>
                <span class="price">₹220</span>
              </div>
              <p>Fluffy pancake stack topped with butter and maple syrup.</p>
            </div>
          </div>

          <div class="menu-card">
            <img src="red images.jpg" alt="Red Velvet Cake">
            <div class="menu-card-body">
              <div class="menu-item">
                <h3>Red Velvet Cake</h3>
                <span class="price">₹240</span>
              </div>
              <p>Soft layered red velvet sponge with smooth cream cheese frosting.</p>
            </div>
          </div>
        </div>
      </section>

      <p class="note">Menu and prices are for this student project and may change with the season.</p>
    </main>

    <footer class="site-footer">
      <p>Designed &amp; developed by <strong>Dineesh A</strong> | Reg. No. 26015651</p>
    </footer>
  </div>
</body>
</html>


### `administration.html`
html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Little Lemon Cafe | Administration</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="container">
    <header class="site-header">
      <a class="brand" href="index.html">🍋 LITTLE LEMON</a>
      <nav class="main-nav">
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a class="active" href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
      </nav>
    </header>

    <main>
      <div class="page-heading">
        <p class="tag">The people behind the cafe</p>
        <h1>Meet our team.</h1>
        <p>Good food and great coffee are a team effort. Say hello to our administration team.</p>
      </div>

      <section class="team-grid">
        <div class="team-card">
          <img src="dhoni image.jpg" alt="MS Dhoni">
          <div class="team-info">
            <p class="tag">Leadership</p>
            <h2>MS Dhoni</h2>
            <p>Cafe Director</p>
          </div>
        </div>

        <div class="team-card">
          <img src="surya images.jpg" alt="Suriya">
          <div class="team-info">
            <p class="tag">Management</p>
            <h2>Suriya</h2>
            <p>Cafe Manager</p>
          </div>
        </div>

        <div class="team-card">
          <img src="vijay images.jpg" alt="Vijay">
          <div class="team-info">
            <p class="tag">Operations</p>
            <h2>Vijay</h2>
            <p>Operations &amp; Quality Head</p>
          </div>
        </div>
      </section>

      <p class="note">Team details and roles are illustrative for this student project.</p>
    </main>

    <footer class="site-footer">
      <p>Designed &amp; developed by <strong>Dineesh A</strong> | Reg. No. 26015651</p>
    </footer>
  </div>
</body>
</html>

### `contact.html`
html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Little Lemon Cafe | Contact Us</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="container">
    <header class="site-header">
      <a class="brand" href="index.html">🍋 LITTLE LEMON</a>
      <nav class="main-nav">
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a class="active" href="contact.html">Contact Us</a>
      </nav>
    </header>

    <main>
      <div class="page-heading">
        <p class="tag">We'd love to see you</p>
        <h1>Come on in. Stay a while.</h1>
        <p>For reservations, celebrations or just a question, get in touch.</p>
      </div>

      <section class="contact-grid">
        <div class="contact-box">
          <p class="tag">Find us</p>
          <h2>Little Lemon Cafe</h2>
          <address>
            18 Orchard Street<br>
            Chennai, Tamil Nadu 600034<br>
            India
          </address>

          <div class="contact-detail">
            <span>Call us</span>
            <a href="tel:+914442001860">+91 44 4200 1860</a>
          </div>

          <div class="contact-detail">
            <span>Email us</span>
            <a href="mailto:hello@littlelemon.example">hello@littlelemon.example</a>
          </div>

          <div class="contact-detail">
            <span>Opening hours</span>
            <p>
              Mon - Fri, 8 am - 10 pm<br>
              Saturday, 8 am - 11 pm<br>
              Sunday, 9 am - 9 pm
            </p>
          </div>
        </div>

        <img class="contact-photo" src="fwad image.jpg" alt="Inside Little Lemon Cafe">
      </section>

      <section class="cta-box">
        <p class="tag">Save your seat</p>
        <h2>Good coffee tastes better together.</h2>
        <p>Please call us to reserve a table or ask about your next get-together.</p>
        <a class="btn" href="tel:+914442001860">Call the cafe &rarr;</a>
      </section>

      <p class="note">Contact details are sample information for this student project.</p>
    </main>

    <footer class="site-footer">
      <p>Designed &amp; developed by <strong>Dineesh A</strong> | Reg. No. 26015651</p>
    </footer>
  </div>
</body>
</html>


### `style.css`
css
/* Basic styles for Little Lemon website */

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: Arial, Helvetica, sans-serif;
  background-color: #f2f2ed;
  color: #263a35;
  line-height: 1.6;
}

.container {
  max-width: 1100px;
  margin: 0 auto;
  padding: 20px;
}

/* Header and Navigation */
.site-header {
  text-align: center;
  margin-bottom: 30px;
}

.brand {
  display: inline-block;
  text-decoration: none;
  color: #31564b;
  font-family: Georgia, serif;
  font-size: 32px;
  font-weight: bold;
  letter-spacing: 3px;
  margin: 10px 0 20px;
}

.main-nav {
  background-color: #31564b;
  padding: 14px 20px;
  border-radius: 12px;
  display: flex;
  justify-content: center;
  gap: 30px;
}

.main-nav a {
  color: #ffffff;
  text-decoration: none;
  font-size: 17px;
  font-weight: bold;
  padding: 6px 12px;
  border-radius: 6px;
}

.main-nav a:hover {
  background-color: #203e36;
}

.main-nav a.active {
  color: #e5c75d;
}

/* Hero Section */
.hero {
  background-image: linear-gradient(rgba(19, 43, 36, 0.72), rgba(19, 43, 36, 0.72)),
    url("fwad images3.jpg");
  background-size: cover;
  background-position: center;
  color: #ffffff;
  padding: 60px 40px;
  border-radius: 16px;
  margin-bottom: 30px;
}

.hero .tag {
  color: #e5c75d;
  font-size: 13px;
  font-weight: bold;
  text-transform: uppercase;
  letter-spacing: 1px;
  margin-bottom: 10px;
}

.hero h1 {
  font-family: Georgia, serif;
  font-size: 46px;
  line-height: 1.15;
  margin-bottom: 15px;
}

.hero p {
  max-width: 500px;
  font-size: 17px;
  margin-bottom: 22px;
}

.btn {
  display: inline-block;
  background-color: #e5c75d;
  color: #263a35;
  text-decoration: none;
  font-weight: bold;
  padding: 12px 20px;
  border-radius: 6px;
}

.btn:hover {
  background-color: #f0d875;
}

/* Home Feature Cards */
.cards-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.card {
  background-color: #f3e2cd;
  border-radius: 14px;
  overflow: hidden;
}

.card img {
  width: 100%;
  height: 200px;
  object-fit: cover;
  display: block;
}

.card-body {
  padding: 20px;
}

.tag {
  color: #31564b;
  font-size: 12px;
  font-weight: bold;
  text-transform: uppercase;
  letter-spacing: 1px;
  margin-bottom: 6px;
}

.card-body h2 {
  font-family: Georgia, serif;
  font-size: 24px;
  margin-bottom: 10px;
}

.card-body p {
  margin-bottom: 15px;
  font-size: 15px;
}

.text-link {
  color: #31564b;
  font-weight: bold;
  text-decoration: underline;
}

.hours-list {
  list-style: none;
  font-size: 14px;
}

.hours-list li {
  display: flex;
  justify-content: space-between;
  padding: 6px 0;
  border-bottom: 1px solid #d9c8b4;
}

.hours-list li:last-child {
  border-bottom: none;
}

/* Inner Page Heading */
.page-heading {
  margin-bottom: 30px;
}

.page-heading h1 {
  font-family: Georgia, serif;
  font-size: 44px;
  line-height: 1.15;
  margin-bottom: 10px;
}

.page-heading p {
  color: #65716a;
  font-size: 17px;
}

/* Menu Page */
.menu-section {
  margin-bottom: 30px;
}

.menu-section h2 {
  font-family: Georgia, serif;
  font-size: 26px;
  padding-bottom: 8px;
  border-bottom: 1px solid #d9d7ca;
  margin-bottom: 15px;
}

.menu-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.menu-card {
  background-color: #f3e2cd;
  border-radius: 14px;
  overflow: hidden;
}

.menu-card img {
  width: 100%;
  height: 200px;
  object-fit: cover;
  display: block;
}

.menu-card-body {
  padding: 18px;
}

.menu-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  margin-bottom: 8px;
}

.menu-item h3 {
  font-size: 19px;
  color: #203e36;
}

.menu-card-body p {
  font-size: 14px;
  color: #65716a;
}

.price {
  font-weight: bold;
  color: #9b563a;
  white-space: nowrap;
}

.note {
  margin-top: 20px;
  font-size: 14px;
  color: #65716a;
  font-style: italic;
}

/* Administration Page */
.team-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.team-card {
  background-color: #f3e2cd;
  border-radius: 14px;
  overflow: hidden;
}

.team-card img {
  width: 100%;
  height: 280px;
  object-fit: cover;
  object-position: top;
  display: block;
}

.team-info {
  padding: 18px;
}

.team-info h2 {
  font-family: Georgia, serif;
  font-size: 22px;
  margin-bottom: 4px;
}

.team-info p:last-child {
  color: #65716a;
  font-size: 15px;
}

/* Contact Page */
.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  margin-bottom: 25px;
}

.contact-box {
  background-color: #f3e2cd;
  padding: 28px;
  border-radius: 14px;
}

.contact-box h2 {
  font-family: Georgia, serif;
  font-size: 28px;
  margin-bottom: 10px;
}

.contact-box address {
  font-style: normal;
  margin-bottom: 18px;
}

.contact-detail {
  padding: 12px 0;
  border-top: 1px solid #d9c8b4;
}

.contact-detail span {
  display: block;
  font-size: 12px;
  font-weight: bold;
  text-transform: uppercase;
  color: #31564b;
  margin-bottom: 4px;
}

.contact-detail a {
  color: #263a35;
  font-weight: bold;
}

.contact-photo {
  width: 100%;
  height: 100%;
  min-height: 350px;
  object-fit: cover;
  border-radius: 14px;
  display: block;
}

.cta-box {
  background-color: #31564b;
  color: #ffffff;
  padding: 30px;
  border-radius: 14px;
}

.cta-box .tag {
  color: #e5c75d;
}

.cta-box h2 {
  font-family: Georgia, serif;
  font-size: 32px;
  margin-bottom: 10px;
}

.cta-box p {
  margin-bottom: 18px;
}

/* Footer */
.site-footer {
  margin-top: 40px;
  padding-top: 20px;
  border-top: 2px solid #31564b;
  text-align: center;
  color: #31564b;
  font-size: 15px;
}

.site-footer strong {
  color: #a74e3b;
}

/* Responsive Design for Smaller Screens */
@media (max-width: 768px) {
  .main-nav {
    flex-direction: column;
    align-items: center;
    gap: 8px;
  }

  .hero {
    padding: 35px 20px;
  }

  .hero h1,
  .page-heading h1 {
    font-size: 32px;
  }

  .cards-grid,
  .menu-grid,
  .team-grid,
  .contact-grid {
    grid-template-columns: 1fr;
  }
}
```

## OUTPUT:

- **Home Page (`index.html`)**: Displays the Little Lemon Cafe header, navigation bar, coffee-themed hero banner with a call-to-action button, and three feature cards (Cafe Menu, Book a Table, and Opening Hours).
![alt text](Home.png)
- **Menu Page (`menu.html`)**: Displays Coffee & Tea (Signature Latte, Masala Chai) and Bakery & Desserts (Butter Croissant, Chocolate Chip Cookies, Classic Pancakes, Red Velvet Cake) with local item photos and prices.
![alt text](Menu.png)
- **Administration Page (`administration.html`)**: Displays the three team members (MS Dhoni, Suriya, and Vijay) with portrait photos, roles, and departments.
![alt text](Administration.png)
- **Contact Page (`contact.html`)**: Displays the cafe address, phone number, email, opening hours, cafe interior photo, and reservation call-to-action.
![alt text](<Contact info.png>)

## RESULT:
The program for designing a static Restaurant website using HTML and CSS is completed successfully.
