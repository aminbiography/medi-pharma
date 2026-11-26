# Medi Pharma 
## Pharmaceutical & Healthcare Website

---

**Live Url:**  https://aminbiography.github.io/medi-pharma/
  
---

A responsive pharmaceutical and healthcare company website built with HTML5, CSS3, and vanilla JavaScript. The website presents company information, pharmaceutical services, healthcare-related offerings, and contact details through a clean and structured interface.

## Overview

Medi Pharma is a pharmaceutical and healthcare website concept designed to introduce a company and showcase its services. It provides visitors with information about prescription medications, over-the-counter products, pharmaceutical consultations, and contact details.

The website features a navigation menu, welcome banner, company overview, service sections, contact information, and an embedded Google Maps display. Its responsive layout adapts the navigation and service presentation for smaller screens.

## Project Objective

The primary objective of this project is to develop a responsive pharmaceutical and healthcare website that presents company information and service offerings in an accessible and organized format.

The project aims to:

- Create a professional website layout for a pharmaceutical and healthcare company.
- Present company information through an About Us section.
- Highlight prescription medications and over-the-counter products.
- Introduce pharmaceutical consultation services.
- Provide accessible contact information.
- Integrate Google Maps for location display.
- Implement responsive navigation for desktop and mobile screens.
- Explore practical applications of HTML, CSS, and JavaScript in front-end web development.

## Website Features

### 1. Header and Navigation

- Medi Pharma brand identity.
- Navigation links to About, Services, and Contact sections.
- Hamburger menu for mobile navigation.
- JavaScript-powered menu toggle functionality.

### 2. Welcome Banner

- Hero section with a background image.
- Centered welcome message.
- Background image positioning and cover styling.
- Text shadow for improved visual contrast.

### 3. About Us

- Company introduction.
- Pharmaceutical and healthcare-focused description.
- Information about the company's mission and service approach.
- Centered content layout.

### 4. Pharmaceutical & Healthcare Services

The website highlights three main service categories.

**Prescription Medications**

Presents information about prescription medications intended to address different medical conditions.

**Over-the-Counter Products**

Highlights non-prescription products, including vitamins, supplements, and personal care products.

**Pharmaceutical Consultation**

Introduces consultation services covering medication usage, possible side effects, and health management guidance.

### 5. Contact Us

- Email contact information.
- Telephone contact information.
- Embedded Google Maps location.
- Dedicated contact section.

### 6. Footer

- Company name.
- Copyright information.
- Consistent footer styling.

### 7. Responsive Web Design

- CSS media queries for screens up to 768px.
- Mobile-friendly hamburger navigation.
- Responsive service layout.
- CSS Flexbox for content alignment.
- Adaptable navigation and content presentation.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Website structure and content |
| CSS3 | Styling and visual presentation |
| Vanilla JavaScript | Interactive navigation |
| CSS Flexbox | Layout and alignment |
| CSS Media Queries | Responsive design |
| Google Maps Embed | Location display |
| External Image | Hero banner background |

## Project Structure

```text
medi-pharma/
│
├── index.html
└── README.md
```

The supplied implementation contains HTML, CSS, and JavaScript together in a single HTML document.

## Getting Started

### Prerequisites

- A modern web browser.
- A code editor such as Visual Studio Code.
- Git (optional).

### Clone the Repository

```bash
git clone https://github.com/aminbiography/medi-pharma.git
```

### Navigate to the Project Directory

```bash
cd medi-pharma
```

### Run the Website

Open `index.html` in a web browser.

Alternatively, use the Live Server extension in Visual Studio Code to run the website locally.

## Website Navigation

| Navigation | Description |
|---|---|
| About | Introduces the company |
| Services | Presents pharmaceutical and healthcare services |
| Contact | Displays contact information and an embedded map |

## Key Implementation Details

### JavaScript Navigation

The `toggleMenu()` function controls the mobile navigation menu by adding or removing the `active` CSS class.

```javascript
function toggleMenu() {
    const menu = document.querySelector('.menu');
    menu.classList.toggle('active');
}
```

### Responsive Design

A CSS media query adjusts the navigation and service layout for screens with a maximum width of 768px.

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

Medi Pharma is a front-end pharmaceutical and healthcare website design project. It demonstrates company presentation, service information, responsive navigation, contact details, and map integration.

The supplied implementation does not include:

- Online medicine purchasing.
- Prescription submission or processing.
- Patient registration or authentication.
- Appointment booking.
- Online payment processing.
- Backend database integration.

## Author

**Mohammad Aminul Islam**

- GitHub: [@aminbiography](https://github.com/aminbiography)
- Repository: [Medi Pharma](https://github.com/aminbiography/medi-pharma)

---

## License

This project is licensed under the **MIT License**.

Copyright (c) 2026 Mohammad Aminul Islam

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

#MediPharma #PharmaceuticalWebsite #HealthcareWebsite #PharmacyWebsite #PharmaceuticalServices #HealthcareServices #HTML #HTML5 #CSS #CSS3 #JavaScript #VanillaJavaScript #ResponsiveWebDesign #FrontendDevelopment #WebDevelopment #WebDesign #Flexbox #CSSMediaQueries #GoogleMaps #GitHub #MohammadAminulIslam

---
