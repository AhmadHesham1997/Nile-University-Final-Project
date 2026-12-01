# Personal Portfolio Website

A responsive personal portfolio website for **Rayan Adlrdard**, a front-end developer. The project is built with semantic HTML and custom CSS and is suitable for showcasing services, projects, contact details, and partner logos.

## Features

- Responsive desktop, tablet, and mobile layouts
- Hero introduction section
- Services and skills showcase
- Portfolio image gallery
- Contact form with required fields
- Contact information panel
- Partner logo section
- Smooth scrolling and keyboard focus styles
- Reduced-motion support for users who prefer less animation

## Built With

- HTML5
- CSS3
- SVG and image assets

No framework, package manager, or build step is required.

## Project Structure

```text
Final-Project/
├── Assets/
│   ├── icons/
│   └── images/
├── Pages/
│   ├── index.html
│   └── styles.css
└── README.md
```

- `Pages/index.html` contains the page content and structure.
- `Pages/styles.css` contains all layout and responsive styling.
- `Assets/images/` contains portfolio and portrait images.
- `Assets/icons/` contains service, contact, and partner icons.

## Getting Started

### Option 1: Open directly

Open `Pages/index.html` in a web browser.

### Option 2: Use VS Code Live Server

1. Open the project in VS Code.
2. Install the **Live Server** extension.
3. Right-click `Pages/index.html`.
4. Select **Open with Live Server**.

The browser should open automatically and display the portfolio.

## Customization

Update the following files to personalize the website:

- Change the name, introduction, services, and contact details in `Pages/index.html`.
- Replace portfolio and portrait images in `Assets/images/`.
- Replace or add icons in `Assets/icons/`.
- Change colors and layout settings in `Pages/styles.css`.

The main theme colors are CSS variables at the top of `styles.css`:

```css
:root {
  --accent: #ffb400;
  --ink: #2b2b2b;
  --muted: #767676;
  --surface: #ffffff;
  --canvas: #f0f0f6;
}
```

## Contact Form

The contact form currently validates required fields in the browser. It uses `action="#"` and does not send messages to a server or email service. To make it functional, connect it to a form service or add a backend endpoint.

## License

This project was created for an academic final project.
