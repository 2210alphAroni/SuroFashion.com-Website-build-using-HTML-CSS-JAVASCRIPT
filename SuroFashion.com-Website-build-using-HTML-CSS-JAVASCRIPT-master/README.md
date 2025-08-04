🌐 Project Name: SuroFashion
📌 Project Overview:
SuroFashion is a frontend web application focused on product education and brand presentation in the fashion industry. It provides users with:

Informative content about product design

Basic site navigation for viewing products, settings, and contact info

A sign-up prompt and contact options

Links to social media and developer portfolio

🧱 Structure Breakdown:
1. Head Section
html
Copy
Edit
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>SuroFashion</title>
  <link rel="stylesheet" href="main.css">
  <link rel="icon" type="image/png" href="1_imresizer.jpg" />
</head>
Responsive design using viewport meta tag

Custom CSS via main.css

A favicon icon (1_imresizer.jpg)

Page title: SuroFashion

2. Navigation Bar (Header)
html
Copy
Edit
<nav class="sub-container">
  <a href=""><img src="1.png" /></a>
  <ul>
    <li><a href="index.html">Home</a></li>
    <li><a href="productlist.html">ProductList</a></li>
    <li><a href="settings.html">Settings</a></li>
    <li><a href="contact.html">Contact</a></li>
  </ul>
  <form class="search-form">
    <input type="text" name="search" placeholder="Search..." />
    <button type="submit">Go</button>
  </form>
</nav>
Navigation includes:

Home

Product list

Settings

Contact page

A search bar for exploring content or products

Brand logo (image 1.png)

3. Main Content Area
Contains 4 informational cards:

🧩 Card 1: What Is Product Design?
Introduces the concept

Focuses on user-centered innovation

Emphasizes intuitive usability

📜 Card 2: History Of Product Design
Covers:

Early tool development

Industrial Revolution impact on mass production

Use of new materials and design aesthetics

🔁 Card 3: Process of Product Design
Explains:

Research & analysis phase

Ideation and brainstorming

Highlights user feedback and innovation

🧠 Card 4: Product Designer vs UX Designer
Differentiates:

Product designers: manage lifecycle, business focus

UX designers: focus on interface, user experience

Clear focus and role comparison

4. Footer Section
html
Copy
Edit
<footer class="footer">
  ...
  <h3>The shop for creative brands®</h3>
  <h4>DHAKA</h4>
  <p>Contact emails and phone numbers</p>
  <h4>STAY UPDATED? → Sign up link</h4>
  <h4>Follow us</h4>
  <div class="social-icons">Facebook, GitHub, LinkedIn</div>
  ...
</footer>
Contains:

Branding line

Two Dhaka contact addresses with email & phone

Sign-up encouragement with link to signup.html

Social media icons: Facebook, GitHub, LinkedIn

Developer credit: Md. Nabinur Islam Roni

5. Popup (Commented Out)
html
Copy
Edit
<!-- This is the popup shown on home load -->
<!-- <div class="overlay"> ... </div> -->
A welcome popup prompting the user to sign up

Currently commented out but available for later use

🛠 Technologies Used:
HTML5

CSS (linked via main.css)

Responsive layout via viewport

Static site navigation

External links and forms

✅ Functional Pages Expected (from links):
productlist.html – Product catalog

settings.html – User or app settings

contact.html – Contact form or info

signup.html – Signup page

📂 Assets Expected:
1.png (Logo)

1_imresizer.jpg (Favicon)

main.css (Stylesheet)

Social icons from external sources (Flaticon)

💡 Future Enhancements (Suggestions):
Add interactivity using JavaScript (popup, dynamic content)

Implement a backend (e.g., Django or Node.js) to support:

Product database

User authentication

Search functionality

Include responsiveness testing for mobile/tablet

Use a CSS framework like Bootstrap or Tailwind for layout optimization
