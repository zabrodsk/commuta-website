# Commuta Website

This repository contains a simple, static landing page for **Commuta**, a community ride‑sharing platform for schools.

The page is built using **Tailwind CSS** loaded via CDN and plain HTML/JavaScript, so it requires no build tools or frameworks to run. It mirrors the prototype used during early development of Commuta, featuring sections that describe the idea, how the service works, safety measures, founder information, and a waitlist form.

## Getting started

To preview the site locally:

```bash
git clone https://github.com/your‑github‑username/commuta-website.git
cd commuta-website
open index.html
```

Since Tailwind and all scripts are loaded via CDN, you can simply open `index.html` in your browser to view the site. If you plan to deploy it, upload the contents of this folder to your web server of choice.

## Waitlist form

The waitlist form on the site triggers a `mailto:` link. When a visitor submits their email address, their email client will open a pre‑filled message addressed to the Commuta team (currently set to `Dusan.Zabrodsky@gmail.com`). You can update the recipient address or the subject/body text by editing the JavaScript function in `index.html`.

## Logo

The Commuta logo used on the page is stored in the `logo.png` file. Feel free to replace it with a different image by swapping out this file. Ensure the filename remains `logo.png` or update the `<img>` tag in the `header` of `index.html` accordingly.

## License

This project is provided for demonstration and educational purposes. See LICENSE (if provided) for more details.