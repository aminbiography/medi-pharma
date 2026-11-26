Live Url:  https://aminbiography.github.io/medi-pharma/
  
---

# Medi Pharma

A responsive pharmaceutical company website concept built with HTML5, CSS3, and vanilla JavaScript. The website presents company information, pharmaceutical services, and contact details through a simple, structured interface.

## Overview

Medi Pharma is a pharmaceutical website design that introduces a healthcare-focused company and highlights its services. It features a navigation menu, welcome banner, company overview, service descriptions, contact information, and an embedded Google Maps location.

The website uses custom CSS styling and JavaScript to provide responsive navigation on smaller screens.

## Project Objective

The primary objective of this project is to develop a clean, responsive pharmaceutical company website that presents essential business information and services in an accessible format.

The project aims to:

- Create a structured website layout for a pharmaceutical company.
- Present company information through an About Us section.
- Highlight pharmaceutical products and consultation services.
- Provide accessible contact information for visitors.
- Integrate an embedded Google Maps display.
- Implement responsive navigation for desktop and mobile screens.
- Explore the practical use of HTML, CSS, and JavaScript in website development.

## Website Features

### 1. Header and Navigation

- Medi Pharma brand name and navigation menu.
- Navigation links to About, Services, and Contact sections.
- Hamburger menu for smaller screens.
- JavaScript-powered menu toggle functionality.

### 2. Welcome Banner

- Full-width hero section.
- Background image with centered welcome text.
- Background positioning and cover styling.

### 3. About Us

- Company introduction.
- Description of pharmaceutical and healthcare objectives.
- Centered content layout with readable typography.

### 4. Our Services

The website highlights three main service categories:

**Prescription Medications**

Provides information about prescription medications for different medical conditions.

**Over-the-Counter Products**

Highlights non-prescription products, including vitamins, supplements, and personal care items.

**Pharmaceutical Consultation**

Introduces consultation services covering medication usage, side effects, and health management guidance.

### 5. Contact Us

- Email contact information.
- Telephone contact information.
- Embedded Google Maps display.

### 6. Footer

- Copyright information.
- Company name and website footer styling.

### 7. Responsive Design

- CSS media queries for screens up to 768px.
- Mobile navigation menu.
- Vertically arranged service items on smaller screens.
- Flexible layout using CSS Flexbox.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Website structure and content |
| CSS3 | Styling, layout, and responsive design |
| Vanilla JavaScript | Hamburger menu interaction |
| CSS Flexbox | Navigation and content alignment |
| CSS Media Queries | Responsive screen layouts |
| Google Maps Embed | Location display |
| External Image | Hero banner background |

## Project Structure

```text
medi-pharma/
│
├── index.html
└── README.md
```

The supplied implementation places the HTML, CSS, and JavaScript together in a single HTML document.

## Getting Started

### Prerequisites

- A modern web browser.
- A code editor such as Visual Studio Code.
- Git (optional, for cloning the repository).

### Installation

Clone the repository:

```bash
git clone https://github.com/aminbiography/medi-pharma.git
```

Navigate to the project directory:

```bash
cd medi-pharma
```

### Run the Website

Open `index.html` in your preferred web browser.

Alternatively, use the Live Server extension in Visual Studio Code to preview the website locally.

## Website Navigation

The navigation menu provides access to the following sections:

| Navigation Item | Section |
|---|---|
| About | Company introduction |
| Services | Pharmaceutical service descriptions |
| Contact | Contact information and map |

## Implementation Details

### Responsive Navigation

The hamburger menu uses a JavaScript function to toggle the `active` class on the navigation menu.

```javascript
function toggleMenu() {
    const menu = document.querySelector('.menu');
    menu.classList.toggle('active');
}
```

### Responsive Layout

A CSS media query changes the navigation and service layout on screens with a maximum width of 768px.

```css
@media (max-width: 768px) {
    .menu {
        display: none;
        flex-direction: column;
    }

    .hamburger {
        display: flex;
    }

    .menu.active {
        display: flex;
    }

    .services-list {
        flex-direction: column;
        align-items: center;
    }
}
```

## External Resources

- **Google Maps:** Embedded map for displaying a geographic location.
- **Hero Background Image:** Externally hosted image from Pinterest.
- **Google Maps Embed:** [Google Maps](https://www.google.com/maps)

## Project Scope

Medi Pharma is a front-end website design project. It demonstrates company presentation, service information, contact details, responsive navigation, and embedded map integration.

The supplied implementation does not include online medicine purchasing, prescription processing, user authentication, appointment booking, payment processing, or a backend database.

## Author

**Mohammad Aminul Islam**

- GitHub: [@aminbiography](https://github.com/aminbiography)
- Repository: [medi-pharma](https://github.com/aminbiography/medi-pharma)

## License

This project is intended to be licensed under the **MIT License**.

Copyright (c) Mohammad Aminul Islam

See the [LICENSE](LICENSE) file for the complete license terms.

---

---

#MediPharma #PharmaceuticalWebsite #HealthcareWebsite #PharmacyWebsite #HTML #HTML5 #CSS #CSS3 #JavaScript #VanillaJavaScript #ResponsiveWebDesign #FrontendDevelopment #WebDevelopment #WebDesign #Flexbox #CSSMediaQueries #GoogleMaps #GitHub #MohammadAminulIslam

---
