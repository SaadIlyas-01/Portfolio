# Personal Portfolio Website

A multi-page personal portfolio website for **Muhammad Saad Ilyas**, a Front-End Web Developer based in Lahore, Pakistan. The site is built with plain HTML and CSS and showcases an introduction, background, project work, and contact details across four pages.

## Pages

### Home (`Home.html`)
- Hero section with profile picture, title ("A Front-End Web Developer"), name, and a short intro message
- "Latest Work and Featured" showcase box with a signature and a projects link
- Blog / GFonts highlight section
- Specialization / services icons section
- "Stay With Me" social profiles section (Instagram, browser/web icon)
- Stats row highlighting project count, front-end technologies, and skills
- "Let's work together" call-to-action
- Shared site footer with navigation links and copyright

### About (`About.html`)
- Self-summary section with photo and a description of skills and background (HTML, CSS, JavaScript, React.js)
- Learning Experience section (Front-End Development, self-learning, personal projects, 2025–Present)
- Education section (BS in Computer Science, NCBA&E, Jun 2023–Present)
- Same stats row and "Let's work together" CTA as the Home page
- Shared site footer

### Works (`Works.html`)
- "All Projects" showcase grid featuring:
  - Responsive Landing Page (Web Design)
  - Weather App (Web App)
  - Calculator App (Web App)
  - Rock Paper Scissors (Web Game)
- Same stats row and "Let's work together" CTA as the other pages
- Shared site footer

### Contact (`Contact.html`)
- Contact Info section with email, phone number, and location (Lahore, Pakistan)
- Social Info section with Instagram and browser/web icons
- Contact form (Name, Email, Subject, Message fields with a Send Message button — front-end markup only, no backend/form handling included)
- Shared site footer

## Project Structure

```
├── Home.html
├── Home.css
├── About.html
├── About.css
├── Works.html
├── Works.css
├── Contact.html
├── Contact.css
└── images/          # Referenced by all pages (not included in this archive)
```

Each page has its own dedicated stylesheet (`Home.css`, `About.css`, `Works.css`, `Contact.css`). Every page also references image assets from an `images/` folder (e.g. `nav-img.png`, `img.jpeg`, `corner-img.png`, `project.avif`, `WEB.png`, `calculator.png`, `game.jpeg`, `email.png`, `phone.png`, `location.png`, `insta.png`, `browser.jpeg`) — this folder was not part of the uploaded ZIP and will need to be added for the images to display.

## Technologies Used

- **HTML5** — page structure and content
- **CSS3** — page-specific styling (Arial/Helvetica font stack throughout)

No JavaScript, CSS frameworks, or build tools are used — this is a static, framework-free HTML/CSS project.

## Navigation

All four pages share a consistent navbar (Home, About, Works, Contact, plus a "Let's Talk" button) and footer (with repeated navigation links and a copyright notice), so any page can be used as an entry point.

## Getting Started

Since this is a static site with no dependencies or build step, you can run it locally by simply opening any of the HTML files in a browser:

1. Add an `images/` folder alongside the HTML/CSS files containing the image assets referenced above.
2. Open `Home.html` in your browser (or serve the folder with any static file server).
3. Use the navbar or footer links to move between the Home, About, Works, and Contact pages.

## Author

**Muhammad Saad Ilyas**
Front-End Web Developer — Lahore, Pakistan
