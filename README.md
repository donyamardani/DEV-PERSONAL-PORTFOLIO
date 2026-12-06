# Donya Mardani — Front-End Developer Portfolio

My personal portfolio showcases selected front-end projects, my experience, and ways to get in touch about job opportunities or freelance work.

[Visit the portfolio](https://donyamardani.ir/) · [Connect on LinkedIn](https://www.linkedin.com/in/donya-mardani-293705383/)

## Featured projects

| Project | Description | Links |
| --- | --- | --- |
| Admin Dashboard | React dashboard for managing products, categories, and brands | [Demo](https://donyamardani.github.io/admin-dashbord-base/) · [Code](https://github.com/donyamardani/admin-dashbord-base) |
| Phone Shop | Mobile phone storefront with product search, product pages, and a shopping cart | [Demo](https://donyamardani.github.io/phone-shop/) · [Code](https://github.com/donyamardani/phone-shop) |
| Shopping Site | E-commerce demo with category browsing, a shopping cart, and account registration | [Demo](https://donyamardani.github.io/shopping-site-reaact-project/) · [Code](https://github.com/donyamardani/shopping-site-reaact-project) |

## About the site

The portfolio is built with React, Vite, and Tailwind CSS. It supports English and Persian through i18next and switches to a right-to-left layout for Persian. The contact form uses EmailJS.

## Run locally

You'll need Git, npm, and Node.js 22.12 or newer.

```bash
git clone https://github.com/donyamardani/DEV-PERSONAL-PORTFOLIO.git
cd DEV-PERSONAL-PORTFOLIO
npm ci
npm run dev
```

Open the URL Vite prints in the terminal.

### Configure the contact form

To enable email delivery in your local copy, create a `.env.local` file in the repository root with values from your EmailJS account. Restart the Vite dev server after changing the file.

```dotenv
VITE_EMAILJS_SERVICE_ID=your_service_id
VITE_EMAILJS_TEMPLATE_ID=your_template_id
VITE_EMAILJS_PUBLIC_KEY=your_public_key
```

### Lint and build

```bash
npm run lint
npm run build
```

The production build is written to `dist/`. The [GitHub Actions workflow](.github/workflows/deploy.yml) builds and deploys the site to GitHub Pages.

## Where to update content

| File or directory | Content |
| --- | --- |
| [`src/Sections/Projects.jsx`](src/Sections/Projects.jsx) | Project cards and links to demos and repositories |
| [`src/locales/`](src/locales/) | English and Persian translations |
| [`src/Sections/Contact.jsx`](src/Sections/Contact.jsx) | Contact form and EmailJS integration |
