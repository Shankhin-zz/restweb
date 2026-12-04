# Ex.07 Restaurant Website
## Date:04-12-2026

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
Publish the website in the given URL.

## PROGRAM:
```index.html```
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Olive &amp; Ember | Home</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>

    <header>
        <a href="index.html" class="brand-header">
            <img src="images/logo.svg" alt="Olive & Ember Logo">
            <span class="brand-title">Olive &amp; Ember</span>
        </a>
    </header>

    <nav aria-label="Main Navigation">
        <ul>
            <li><a href="index.html" class="active">Home</a></li>
            <li><a href="menu.html">Menu</a></li>
            <li><a href="administration.html">Administration</a></li>
            <li><a href="contact.html">Contact Us</a></li>
        </ul>
    </nav>

    <main>
        <section class="hero-banner">
            <img src="images/banner.png" alt="Wood-fired Mediterranean dishes at Olive & Ember">
            <div class="hero-overlay">
                <h1>30% Off This Weekend</h1>
                <p>
                    Experience authentic wood-fired Mediterranean cuisine crafted with fresh seasonal ingredients,
                    hand-pressed olive oil, and aromatic herbs. Join us this weekend for an unforgettable dining
                    experience with 30% off all signature platters and hearth-baked flatbreads.
                </p>
            </div>
        </section>

        <section class="cards-grid">
            <article class="feature-card">
                <h2>Our New Menu</h2>
                <img src="images/card-menu.png" alt="Grilled herb skewers on cast iron">
                <p>
                    Discover our newly curated seasonal menu featuring flame-kissed skewers, slow-roasted meats,
                    vibrant mezze platters, and handmade pastas prepared fresh every morning by our culinary team.
                </p>
                <a href="menu.html" class="card-link">See our new menu</a>
            </article>

            <article class="feature-card">
                <h2>Book a table</h2>
                <img src="images/card-table.png" alt="Fresh Mediterranean salmon and quinoa salad">
                <p>
                    Reserve your table in advance for an intimate dinner, family celebration, or weekend brunch.
                    Enjoy warm hospitality in our sunlit courtyard or cozy hearthside dining room.
                </p>
                <a href="contact.html" class="card-link">Book your table now</a>
            </article>

            <article class="feature-card">
                <h2>Opening Hours</h2>
                <img src="images/card-chef.png" alt="Chef plating fresh greens in the kitchen">
                <p>
                    Our wood-fired kitchen and dining room are open throughout the week to serve you freshly
                    prepared meals and handcrafted beverages.
                </p>
                <ul class="hours-list">
                    <li>Mon - Fri: 2pm - 10pm</li>
                    <li>Sat: 2pm - 11pm</li>
                    <li>Sun: 2pm - 9pm</li>
                </ul>
            </article>
        </section>
    </main>

    <footer>
        <div class="footer-top">
            <div class="footer-logo-box">
                <img src="images/logo.svg" alt="Olive & Ember Emblem">
            </div>
            <hr class="footer-line">
        </div>
        <p class="footer-credit">
            Designed and Developed by <span>Shankhin</span>
        </p>
    </footer>

</body>
</html>
```
```menu.html```
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Olive &amp; Ember | Menu</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>

    <header>
        <a href="index.html" class="brand-header">
            <img src="images/logo.svg" alt="Olive & Ember Logo">
            <span class="brand-title">Olive &amp; Ember</span>
        </a>
    </header>

    <nav aria-label="Main Navigation">
        <ul>
            <li><a href="index.html">Home</a></li>
            <li><a href="menu.html" class="active">Menu</a></li>
            <li><a href="administration.html">Administration</a></li>
            <li><a href="contact.html">Contact Us</a></li>
        </ul>
    </nav>

    <main>
        <section class="page-banner">
            <h1>Our Culinary Menu</h1>
            <p>Twelve signature wood-fired dishes, fresh salads, and artisanal desserts crafted daily.</p>
        </section>

        <section class="menu-grid">
            <article class="menu-item">
                <img src="images/card-menu.png" alt="Herb-Grilled Chicken Skewers">
                <div class="menu-item-body">
                    <div class="menu-item-header">
                        <h3>1. Herb-Grilled Chicken Skewers</h3>
                        <span class="menu-price">$14.50</span>
                    </div>
                    <p>Marinated free-range chicken charred over olive wood with bell peppers and garlic-lemon glaze.</p>
                </div>
            </article>

            <article class="menu-item">
                <img src="images/card-table.png" alt="Mediterranean Salmon Bowl">
                <div class="menu-item-body">
                    <div class="menu-item-header">
                        <h3>2. Mediterranean Salmon Bowl</h3>
                        <span class="menu-price">$18.00</span>
                    </div>
                    <p>Seared Atlantic salmon over tri-color quinoa, roasted tomatoes, edamame, and citrus dressing.</p>
                </div>
            </article>

            <article class="menu-item">
                <img src="images/banner.png" alt="Wood-Fired Mezze Platter">
                <div class="menu-item-body">
                    <div class="menu-item-header">
                        <h3>3. Wood-Fired Mezze Platter</h3>
                        <span class="menu-price">$16.00</span>
                    </div>
                    <p>Smoky baba ganoush, whipped hummus, marinated olives, and warm hearth-baked flatbread.</p>
                </div>
            </article>

            <article class="menu-item">
                <img src="images/card-menu.png" alt="Charred Lamb Kofta">
                <div class="menu-item-body">
                    <div class="menu-item-header">
                        <h3>4. Charred Lamb Kofta</h3>
                        <span class="menu-price">$19.50</span>
                    </div>
                    <p>Spiced minced lamb grilled on skewers, served with mint yogurt sauce and sumac onions.</p>
                </div>
            </article>

            <article class="menu-item">
                <img src="images/banner.png" alt="Truffle Mushroom Flatbread">
                <div class="menu-item-body">
                    <div class="menu-item-header">
                        <h3>5. Truffle Mushroom Flatbread</h3>
                        <span class="menu-price">$15.00</span>
                    </div>
                    <p>Stone-baked sourdough topped with wild mushrooms, caramelized onions, and aged parmesan.</p>
                </div>
            </article>

            <article class="menu-item">
                <img src="images/card-table.png" alt="Roasted Beet &amp; Feta Salad">
                <div class="menu-item-body">
                    <div class="menu-item-header">
                        <h3>6. Roasted Beet &amp; Feta Salad</h3>
                        <span class="menu-price">$12.50</span>
                    </div>
                    <p>Honey-roasted golden and red beets, baby arugula, crumbled feta, and toasted walnuts.</p>
                </div>
            </article>

            <article class="menu-item">
                <img src="images/card-menu.png" alt="Smoked Paprika Prawns">
                <div class="menu-item-body">
                    <div class="menu-item-header">
                        <h3>7. Smoked Paprika Prawns</h3>
                        <span class="menu-price">$21.00</span>
                    </div>
                    <p>Jumbo tiger prawns seared in garlic butter, smoked paprika, and fresh parsley.</p>
                </div>
            </article>

            <article class="menu-item">
                <img src="images/banner.png" alt="Saffron Seafood Paella">
                <div class="menu-item-body">
                    <div class="menu-item-header">
                        <h3>8. Saffron Seafood Paella</h3>
                        <span class="menu-price">$24.00</span>
                    </div>
                    <p>Traditional bomba rice simmered with saffron broth, mussels, calamari, and sweet peas.</p>
                </div>
            </article>

            <article class="menu-item">
                <img src="images/card-table.png" alt="Crispy Falafel &amp; Tahini Plate">
                <div class="menu-item-body">
                    <div class="menu-item-header">
                        <h3>9. Crispy Falafel &amp; Tahini Plate</h3>
                        <span class="menu-price">$13.00</span>
                    </div>
                    <p>Golden chickpea and herb fritters served with pickled turnips, tabbouleh, and tahini.</p>
                </div>
            </article>

            <article class="menu-item">
                <img src="images/card-menu.png" alt="Rosemary Ribeye Steak">
                <div class="menu-item-body">
                    <div class="menu-item-header">
                        <h3>10. Rosemary Ribeye Steak</h3>
                        <span class="menu-price">$28.50</span>
                    </div>
                    <p>Prime cut ribeye grilled over embers with rosemary compound butter and charred asparagus.</p>
                </div>
            </article>

            <article class="menu-item">
                <img src="images/banner.png" alt="Artisan Rigatoni Arrabbiata">
                <div class="menu-item-body">
                    <div class="menu-item-header">
                        <h3>11. Artisan Rigatoni Arrabbiata</h3>
                        <span class="menu-price">$15.50</span>
                    </div>
                    <p>Bronze-die rigatoni tossed in spicy San Marzano tomato sauce, fresh basil, and pecorino.</p>
                </div>
            </article>

            <article class="menu-item">
                <img src="images/card-table.png" alt="Pistachio Honey Baklava">
                <div class="menu-item-body">
                    <div class="menu-item-header">
                        <h3>12. Pistachio Honey Baklava</h3>
                        <span class="menu-price">$9.00</span>
                    </div>
                    <p>Crisp phyllo pastry layered with roasted Antep pistachios and orange-blossom honey syrup.</p>
                </div>
            </article>
        </section>
    </main>

    <footer>
        <div class="footer-top">
            <div class="footer-logo-box">
                <img src="images/logo.svg" alt="Olive & Ember Emblem">
            </div>
            <hr class="footer-line">
        </div>
        <p class="footer-credit">
            Designed and Developed by <span>Shankhin</span>
        </p>
    </footer>

</body>
</html>
```
```contact.html```
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Olive &amp; Ember | Contact Us</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>

    <header>
        <a href="index.html" class="brand-header">
            <img src="images/logo.svg" alt="Olive & Ember Logo">
            <span class="brand-title">Olive &amp; Ember</span>
        </a>
    </header>

    <nav aria-label="Main Navigation">
        <ul>
            <li><a href="index.html">Home</a></li>
            <li><a href="menu.html">Menu</a></li>
            <li><a href="administration.html">Administration</a></li>
            <li><a href="contact.html" class="active">Contact Us</a></li>
        </ul>
    </nav>

    <main>
        <section class="page-banner">
            <h1>Contact Us &amp; Reservations</h1>
            <p>We would love to hear from you. Visit us, call us, or book your table online.</p>
        </section>

        <section class="contact-layout">
            <div class="contact-info-box">
                <h2>Get in Touch</h2>

                <div class="contact-detail">
                    <strong>Address</strong>
                    <p>428 Olive Grove Avenue, Suite 100<br>Chicago, IL 60611</p>
                </div>

                <div class="contact-detail">
                    <strong>Phone</strong>
                    <p>+1 (312) 555-0194</p>
                </div>

                <div class="contact-detail">
                    <strong>E-mail</strong>
                    <p>reservations@oliveandember.com</p>
                </div>

                <div class="contact-detail">
                    <strong>Opening Hours</strong>
                    <p>Mon - Fri: 2:00 PM - 10:00 PM<br>Sat: 2:00 PM - 11:00 PM<br>Sun: 2:00 PM - 9:00 PM</p>
                </div>
            </div>

            <div class="contact-form-box">
                <h2>Book a Table / Send a Message</h2>
                <form action="#" method="post">
                    <div class="form-group">
                        <label for="name">Full Name</label>
                        <input type="text" id="name" name="name" placeholder="Enter your full name" required>
                    </div>

                    <div class="form-group">
                        <label for="email">Email Address</label>
                        <input type="email" id="email" name="email" placeholder="you@example.com" required>
                    </div>

                    <div class="form-group">
                        <label for="guests">Number of Guests &amp; Preferred Date</label>
                        <input type="text" id="guests" name="guests" placeholder="e.g., 4 guests, Saturday at 7:00 PM" required>
                    </div>

                    <div class="form-group">
                        <label for="message">Special Requests</label>
                        <textarea id="message" name="message" rows="4" placeholder="Dietary preferences, seating requests, or questions..."></textarea>
                    </div>

                    <button type="submit" class="btn-submit">Submit Reservation</button>
                </form>
            </div>
        </section>
    </main>

    <footer>
        <div class="footer-top">
            <div class="footer-logo-box">
                <img src="images/logo.svg" alt="Olive & Ember Emblem">
            </div>
            <hr class="footer-line">
        </div>
        <p class="footer-credit">
            Designed and Developed by <span>Shankhin</span>
        </p>
    </footer>

</body>
</html>
```
```administration.html```
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Olive &amp; Ember | Administration</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>

    <header>
        <a href="index.html" class="brand-header">
            <img src="images/logo.svg" alt="Olive & Ember Logo">
            <span class="brand-title">Olive &amp; Ember</span>
        </a>
    </header>

    <nav aria-label="Main Navigation">
        <ul>
            <li><a href="index.html">Home</a></li>
            <li><a href="menu.html">Menu</a></li>
            <li><a href="administration.html" class="active">Administration</a></li>
            <li><a href="contact.html">Contact Us</a></li>
        </ul>
    </nav>

    <main>
        <section class="page-banner">
            <h1>Our Leadership &amp; Culinary Team</h1>
            <p>Meet the six dedicated professionals guiding Olive &amp; Ember every day.</p>
        </section>

        <section class="team-grid">
            <article class="team-card">
                <img src="images/team-1.png" alt="Marco Rossi - Executive Chef">
                <h3>Marco Rossi</h3>
                <p class="team-role">Executive Chef</p>
                <p>Leads menu innovation and oversees our wood-fired kitchen with 18 years of Mediterranean culinary mastery.</p>
            </article>

            <article class="team-card">
                <img src="images/team-2.svg" alt="Elena Vance - Restaurant Manager">
                <h3>Elena Vance</h3>
                <p class="team-role">Restaurant Manager</p>
                <p>Ensures seamless daily operations, warm guest hospitality, and unforgettable dining experiences.</p>
            </article>

            <article class="team-card">
                <img src="images/team-3.png" alt="Tariq Al-Mansoor - Sous Chef">
                <h3>Tariq Al-Mansoor</h3>
                <p class="team-role">Sous Chef</p>
                <p>Specializes in spice-blended marinades, hearth grilling, and seasonal farm-to-table sourcing.</p>
            </article>

            <article class="team-card">
                <img src="images/team-4.png" alt="Claire Beaumont - Pastry Chef">
                <h3>Claire Beaumont</h3>
                <p class="team-role">Head Pastry Chef</p>
                <p>Crafts artisanal sourdough flatbreads, honeyed baklava, and seasonal Mediterranean desserts.</p>
            </article>

            <article class="team-card">
                <img src="images/team-5.svg" alt="David Chen - Beverage Director">
                <h3>David Chen</h3>
                <p class="team-role">Beverage Director</p>
                <p>Curates our organic wine cellar, botanical mocktails, and specialty espresso pairings.</p>
            </article>

            <article class="team-card">
                <img src="images/team-6.svg" alt="Sofia Morales - Guest Relations Lead">
                <h3>Sofia Morales</h3>
                <p class="team-role">Guest Relations Lead</p>
                <p>Coordinates private dining events, table reservations, and personalized guest celebrations.</p>
            </article>
        </section>
    </main>

    <footer>
        <div class="footer-top">
            <div class="footer-logo-box">
                <img src="images/logo.svg" alt="Olive & Ember Emblem">
            </div>
            <hr class="footer-line">
        </div>
        <p class="footer-credit">
            Designed and Developed by <span>Shankhin</span>
        </p>
    </footer>

</body>
</html>
```
```style.css```
```
:root {
    --bg-page: #F4F4F2;
    --primary: #2D4F3E;
    --nav-bg: #2B2D2F;
    --accent: #C85A32;
    --card-bg: #F9EFE6;
    --text-main: #222222;
    --text-muted: #555555;
    --white: #FFFFFF;
}

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    background-color: var(--bg-page);
    color: var(--text-main);
    font-family: Georgia, "Times New Roman", serif;
    line-height: 1.55;
    max-width: 1120px;
    margin: 0 auto;
    padding: 20px 24px 36px;
}

header {
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 12px 0 22px;
}

.brand-header {
    display: flex;
    align-items: center;
    gap: 16px;
    text-decoration: none;
}

.brand-header img {
    width: 72px;
    height: 72px;
    object-fit: contain;
}

.brand-title {
    font-family: Georgia, "Times New Roman", serif;
    font-size: 2.3rem;
    font-weight: 700;
    letter-spacing: 0.22em;
    color: var(--primary);
    text-transform: uppercase;
}

nav {
    background-color: var(--nav-bg);
    border-radius: 16px;
    margin-bottom: 24px;
    padding: 12px 24px;
}

nav ul {
    list-style: none;
    display: flex;
    justify-content: space-around;
    align-items: center;
    flex-wrap: wrap;
    gap: 12px;
}

nav ul li a {
    color: var(--white);
    text-decoration: none;
    font-family: "Courier New", Courier, monospace;
    font-size: 1.15rem;
    font-weight: 700;
    padding: 6px 14px;
    border-radius: 8px;
    transition: background-color 0.2s ease, color 0.2s ease;
}

nav ul li a:hover,
nav ul li a.active {
    background-color: var(--accent);
    color: var(--white);
}

.hero-banner {
    position: relative;
    border-radius: 16px;
    overflow: hidden;
    min-height: 240px;
    display: flex;
    align-items: flex-end;
    margin-bottom: 24px;
    background-color: var(--primary);
}

.hero-banner img {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
    z-index: 0;
}

.hero-overlay {
    position: relative;
    z-index: 1;
    width: 100%;
    padding: 32px 28px 24px;
    background: linear-gradient(
        to top,
        rgba(20, 24, 22, 0.85) 0%,
        rgba(20, 24, 22, 0.55) 60%,
        rgba(20, 24, 22, 0.15) 100%
    );
    color: var(--white);
}

.hero-overlay h1 {
    font-size: 2.2rem;
    font-weight: 700;
    margin-bottom: 12px;
    text-shadow: 0 2px 6px rgba(0, 0, 0, 0.5);
}

.hero-overlay p {
    font-size: 0.96rem;
    max-width: 820px;
    line-height: 1.5;
    color: #F3F3F3;
}

.cards-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
    margin-bottom: 30px;
}

.feature-card {
    background-color: var(--card-bg);
    border-radius: 16px;
    padding: 22px 20px 24px;
    display: flex;
    flex-direction: column;
}

.feature-card h2 {
    font-size: 1.45rem;
    font-weight: 700;
    color: var(--text-main);
    margin-bottom: 16px;
}

.feature-card img {
    width: 100%;
    height: 200px;
    object-fit: cover;
    border-radius: 4px;
    margin-bottom: 18px;
}

.feature-card p {
    font-size: 0.94rem;
    line-height: 1.55;
    color: var(--text-main);
    margin-bottom: 16px;
}

.feature-card a.card-link {
    color: var(--accent);
    font-size: 0.95rem;
    font-weight: 700;
    text-decoration: underline;
    margin-top: auto;
    align-self: flex-start;
}

.feature-card a.card-link:hover {
    color: var(--primary);
}

.hours-list {
    list-style: none;
    margin-left: 36px;
    font-size: 0.94rem;
    line-height: 1.75;
    color: var(--text-main);
}

.page-banner {
    background-color: var(--primary);
    color: var(--white);
    border-radius: 16px;
    padding: 28px 30px;
    margin-bottom: 24px;
    text-align: center;
}

.page-banner h1 {
    font-size: 2.1rem;
    margin-bottom: 8px;
}

.page-banner p {
    font-size: 1rem;
    color: #E8EDE9;
}

.menu-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
    margin-bottom: 32px;
}

.menu-item {
    background-color: var(--card-bg);
    border-radius: 14px;
    overflow: hidden;
    display: flex;
    flex-direction: column;
    border: 1px solid #E5D9CE;
}

.menu-item img {
    width: 100%;
    height: 180px;
    object-fit: cover;
}

.menu-item-body {
    padding: 16px 18px 18px;
    display: flex;
    flex-direction: column;
    flex: 1;
}

.menu-item-header {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    gap: 8px;
    margin-bottom: 8px;
}

.menu-item-header h3 {
    font-size: 1.15rem;
    color: var(--primary);
}

.menu-price {
    font-family: "Courier New", Courier, monospace;
    font-weight: 700;
    font-size: 1.05rem;
    color: var(--accent);
    white-space: nowrap;
}

.menu-item-body p {
    font-size: 0.9rem;
    color: var(--text-muted);
    line-height: 1.45;
}

.team-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 22px;
    margin-bottom: 32px;
}

.team-card {
    background-color: var(--card-bg);
    border-radius: 16px;
    padding: 22px 18px;
    text-align: center;
    border: 1px solid #E5D9CE;
}

.team-card img {
    width: 150px;
    height: 150px;
    object-fit: cover;
    border-radius: 50%;
    border: 4px solid var(--primary);
    margin-bottom: 14px;
}

.team-card h3 {
    font-size: 1.25rem;
    color: var(--primary);
    margin-bottom: 4px;
}

.team-role {
    font-family: "Courier New", Courier, monospace;
    font-size: 0.92rem;
    font-weight: 700;
    color: var(--accent);
    margin-bottom: 10px;
    text-transform: uppercase;
}

.team-card p {
    font-size: 0.9rem;
    color: var(--text-muted);
}

.contact-layout {
    display: grid;
    grid-template-columns: 1fr 1.2fr;
    gap: 24px;
    margin-bottom: 32px;
}

.contact-info-box,
.contact-form-box {
    background-color: var(--card-bg);
    border-radius: 16px;
    padding: 26px 24px;
    border: 1px solid #E5D9CE;
}

.contact-info-box h2,
.contact-form-box h2 {
    font-size: 1.45rem;
    color: var(--primary);
    margin-bottom: 16px;
}

.contact-detail {
    margin-bottom: 16px;
    font-size: 0.96rem;
}

.contact-detail strong {
    display: block;
    color: var(--accent);
    margin-bottom: 2px;
}

.form-group {
    margin-bottom: 14px;
}

.form-group label {
    display: block;
    font-weight: 700;
    font-size: 0.92rem;
    margin-bottom: 6px;
    color: var(--primary);
}

.form-group input,
.form-group textarea {
    width: 100%;
    padding: 10px 12px;
    border: 1px solid #CFC3B6;
    border-radius: 8px;
    font-family: inherit;
    font-size: 0.95rem;
    background-color: var(--white);
}

.btn-submit {
    background-color: var(--primary);
    color: var(--white);
    border: none;
    padding: 11px 22px;
    border-radius: 8px;
    font-family: "Courier New", Courier, monospace;
    font-size: 1rem;
    font-weight: 700;
    cursor: pointer;
    transition: background-color 0.2s ease;
}

.btn-submit:hover {
    background-color: var(--accent);
}

footer {
    margin-top: 16px;
}

.footer-top {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 24px;
    margin-bottom: 22px;
}

.footer-logo-box {
    border: 2px solid var(--primary);
    padding: 8px;
    width: 66px;
    height: 76px;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
}

.footer-logo-box img {
    width: 44px;
    height: 44px;
    object-fit: contain;
}

.footer-line {
    flex: 1;
    height: 1px;
    background-color: #444444;
    border: none;
}

.footer-credit {
    text-align: center;
    font-size: 0.98rem;
    color: var(--primary);
}

.footer-credit span {
    color: var(--accent);
    font-weight: 700;
}

@media (max-width: 900px) {
    .cards-grid,
    .menu-grid,
    .team-grid {
        grid-template-columns: repeat(2, 1fr);
    }

    .contact-layout {
        grid-template-columns: 1fr;
    }
}

@media (max-width: 600px) {
    .cards-grid,
    .menu-grid,
    .team-grid {
        grid-template-columns: 1fr;
    }

    .brand-title {
        font-size: 1.55rem;
        letter-spacing: 0.14em;
    }
}
```
## OUTPUT:
<img width="1024" height="927" alt="image" src="https://github.com/user-attachments/assets/57b93601-bbf8-4128-b348-33a62bb3d17b" />

<img width="1024" height="927" alt="image" src="https://github.com/user-attachments/assets/df280f31-cb3e-4ffe-99a7-4a636cd9f19e" />

<img width="1024" height="829" alt="image" src="https://github.com/user-attachments/assets/71323b02-515b-4a17-8174-f8bb855b2599" />

<img width="1024" height="829" alt="image" src="https://github.com/user-attachments/assets/7353a043-4f26-4927-9594-21c94b8c14c8" />



## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
