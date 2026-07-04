# HTML5 UP Big Picture Portfolio Template Customization

## Project Overview

This project documents how I customized the **HTML5 UP Big Picture** website template into a professional resume portfolio for IT support, cloud engineering, and cybersecurity roles.

This project focuses on the **HTML, CSS, layout, content, and troubleshooting work** used to transform a default website template into a recruiter-ready portfolio.

---

## Project Goals

- Customize the HTML5 UP Big Picture template for a resume portfolio.
- Replace default template content with professional IT/cloud/cybersecurity branding.
- Add sections for resume, certifications, projects, and contact information.
- Add clickable GitHub project cards.
- Replace the contact form with direct contact options.
- Improve layout with side panels, highlight cards, and responsive project cards.
- Document issues and fixes to show troubleshooting ability.

---

## Technologies Used

- HTML5
- CSS3
- HTML5 UP Big Picture template
- Font Awesome icons
- GitHub links
- Responsive design
- Browser testing

---

## Template Credit

This project uses the **Big Picture** template from HTML5 UP.

Template source:

```text
https://html5up.net
```

The template was customized for a personal resume portfolio and used under the HTML5 UP Creative Commons Attribution license.

---

## Original Template Changes

The original template included default placeholder sections such as:

- Intro
- What I Do
- Who I Am
- My Work
- Contact form
- Footer social icons

The template was updated into a professional portfolio structure:

```text
Home
What I Do
Who I Am
Certifications & Training
My Work
Contact
```

---

## Major Customizations

### 1. Updated Navigation

The navigation was changed from generic template labels to recruiter-friendly sections:

```html
<li><a href="#intro">Home</a></li>
<li><a href="#one">What I Do</a></li>
<li><a href="#two">Who I Am</a></li>
<li><a href="#certifications">Certifications</a></li>
<li><a href="#work">My Work</a></li>
<li><a href="#contact">Contact</a></li>
```

---

### 2. Updated Intro Section

The landing section was customized with a professional headline:

```html
<h2>Hello, I'm Evelio.</h2>
<h3>IT Support • Cloud Engineering • Cybersecurity</h3>
```

A resume button was added:

```html
<a href="resume.pdf" class="button" target="_blank" rel="noopener noreferrer">View Resume</a>
```

---

### 3. Added What I Do Section

The What I Do section was rewritten to focus on:

- IT support
- Cloud engineering
- Cybersecurity
- Troubleshooting
- Documentation
- Azure, AWS, GitHub, and Terraform projects

A side panel was added for quick scanning:

```html
<div class="side-panel left-panel">
    <h3>Tools I Use</h3>
    <ul>
        <li>Windows & Linux</li>
        <li>Azure & AWS</li>
        <li>GitHub & Git</li>
        <li>Terraform</li>
    </ul>
</div>
```

---

### 4. Added Who I Am Section

The Who I Am section was customized to explain professional background, customer service experience, bilingual support, troubleshooting, computer repair, and hands-on learning.

A side panel was added for career direction:

```html
<div class="side-panel right-panel">
    <h3>Career Direction</h3>
    <ul>
        <li>IT Support</li>
        <li>Cloud Support</li>
        <li>Cloud Engineering</li>
        <li>Cybersecurity Support</li>
    </ul>
</div>
```

---

### 5. Added Highlight Cards

Small highlight cards were added under the What I Do and Who I Am sections.

Example:

```html
<ul class="highlights">
    <li><strong>IT Support</strong><span>Troubleshooting, documentation, user support</span></li>
    <li><strong>Cloud Projects</strong><span>Azure, AWS, GitHub, Terraform</span></li>
    <li><strong>Security Focus</strong><span>IAM, least privilege, monitoring basics</span></li>
</ul>
```

CSS added:

```css
.highlights {
    list-style: none;
    padding-left: 0;
    margin: 1.5em 0 0 0;
}

.highlights li {
    background: rgba(255, 255, 255, 0.08);
    border: solid 1px rgba(255, 255, 255, 0.18);
    border-radius: 0.35em;
    padding: 0.9em 1em;
    margin-bottom: 0.8em;
}
```

---

### 6. Added Certifications & Training Section

A new section was added for certifications and training:

```html
<section id="certifications" class="main style3 primary">
```

Items included:

- CompTIA A+
- Microsoft Azure Fundamentals AZ-900
- Google Cybersecurity Certificate
- SOC Analyst Training
- Terraform Hands-On Training

---

### 7. Customized My Work Project Gallery

The original gallery linked to full-size images. It was changed into clickable GitHub project cards.

Each project now includes:

- Project image
- Project title
- Short project description
- Skills used
- View Project on GitHub link

Example:

```html
<article class="from-left">
    <a href="https://github.com/EvelioMorales/Azure-Static-Portfolio-Website-with-Azure-Static-Web-App-GitHub-CI-CD"
       class="project-link"
       target="_blank"
       rel="noopener noreferrer">
        <img src="images/thumbs/01.jpg"
             title="Azure Static Web Apps and GitHub Actions"
             alt="Azure Static Web Apps and GitHub Actions project" />
    </a>

    <h3>Azure Static Web Apps + GitHub CI/CD</h3>
    <p>Built and deployed a static portfolio website using Azure Static Web Apps with GitHub-based CI/CD automation.</p>
    <p><strong>Skills:</strong> Azure Static Web Apps, GitHub Actions, CI/CD, HTML, CSS</p>
    <p>
        <a href="https://github.com/EvelioMorales/Azure-Static-Portfolio-Website-with-Azure-Static-Web-App-GitHub-CI-CD"
           target="_blank"
           rel="noopener noreferrer">
            View Project on GitHub
        </a>
    </p>
</article>
```

---

### 8. Replaced Contact Form

The original contact form was removed because it did not send messages without a backend service.

It was replaced with:

- Email link
- Resume button
- GitHub icon
- LinkedIn icon

```html
<a href="mailto:evmorales101@gmail.com">evmorales101@gmail.com</a>
```

---

### 9. Fixed Footer Placement

The footer was moved inside the `<body>` before the script tags.

Correct structure:

```html
<footer id="footer">
    ...
</footer>

<script src="assets/js/jquery.min.js"></script>
...
</body>
</html>
```

---

## Problems Encountered and Fixes

### Issue 1: Project Cards Looked Crowded

**Problem**

After adding project descriptions and skills, the gallery became crowded because the original gallery layout was designed for images only.

**Fix**

Updated the gallery CSS so each article could grow naturally and only the image container had a fixed height.

```css
.gallery article {
    width: calc(50% - 1em);
    text-align: center;
    margin-bottom: 2em;
}

.gallery .project-link {
    display: block;
    width: 100%;
    height: 18em;
    overflow: hidden;
}
```

---

### Issue 2: Project Images Were Cut Off

**Problem**

Project architecture diagrams appeared cropped.

**Fix**

Used `object-fit: cover` for a consistent visual layout. If full diagrams need to be visible, `object-fit: contain` can be used instead.

```css
.gallery .project-link img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}
```

---

### Issue 3: Project Images Did Not Redirect to GitHub

**Problem**

The original template used gallery/lightbox behavior, so image clicks did not always route to GitHub repositories.

**Fix**

Changed image links from the template image/lightbox class to a custom project link class:

```html
class="project-link"
```

and added CSS to make the full image area clickable.

---

### Issue 4: Extra Closing Tags Broke Layout

**Problem**

Extra closing tags caused layout problems near the gallery and contact section.

**Fix**

Corrected the section ending to:

```html
</div>     <!-- closes gallery -->
</div>     <!-- closes content -->
</section> <!-- closes work section -->
```

---

### Issue 5: Contact Form Did Not Work

**Problem**

The original form used:

```html
<form method="post" action="#">
```

This does not send messages.

**Fix**

Removed the form and replaced it with direct contact links.

---

### Issue 6: Footer Was Outside the HTML Document

**Problem**

The footer was accidentally placed after:

```html
</html>
```

**Fix**

Moved the footer before the script section and before the closing `</body>` tag.

---

## Skills Demonstrated

- HTML structure editing
- CSS layout customization
- Responsive design
- Template customization
- GitHub project linking
- UI/UX improvement
- Accessibility basics through alt text and clear labels
- Troubleshooting broken layout issues
- Replacing nonfunctional form behavior with practical contact links
- Technical documentation

---

## Final Website Sections

```text
Home
What I Do
Who I Am
Certifications & Training
My Work
Contact
Footer
```

---

## Future Improvements

- Add icons to the side panels.
- Add accessibility testing.
- Add a dark/light mode option.
- Add custom domain branding.
- Add a dedicated skills section.
- Add project screenshots inside each project README.
- Improve mobile spacing for project cards.

---

## Related Project

This project focuses on **HTML/CSS customization**. A separate companion project documents how the completed portfolio website was deployed to Azure Static Web Apps with GitHub CI/CD.
