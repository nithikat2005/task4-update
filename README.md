  CODE:
  <!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Responsive Demo — Mobile Friendly</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header class="site-header">
    <div class="container header-inner">
      <div class="brand">
        <a href="#" class="logo">MyBrand</a>
      </div>

   <button class="nav-toggle" aria-expanded="false" aria-controls="main-nav">
        ☰ <span class="sr-only">Toggle navigation</span>
      </button>

      <nav id="main-nav" class="nav">
        <ul class="nav-list">
          <li><a href="#">Home</a></li>
          <li><a href="#">About</a></li>
          <li><a href="#">Services</a></li>
          <li><a href="#">Portfolio</a></li>
          <li><a href="#">Contact</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="container hero-inner">
        <div class="hero-content">
          <h1>Make your website mobile-friendly</h1>
          <p>Mobile-first responsive layout using media queries, flexible images and accessible nav.</p>
          <a class="btn" href="#">Get Started</a>
        </div>
        <div class="hero-image">
          <img src="https://via.placeholder.com/600x360" alt="Demo screenshot" />
        </div>
      </div>
    </section>

   <section class="features">
      <div class="container grid">
        <article class="card">
          <h3>Responsive Grid</h3>
          <p>Columns stack on small screens and sit side-by-side on wider viewports.</p>
        </article>
        <article class="card">
          <h3>Flexible Images</h3>
          <p>Images scale within their containers to avoid overflow.</p>
        </article>
        <article class="card">
          <h3>Accessible Nav</h3>
          <p>Toggle button with ARIA attributes for small-screen navigation.</p>
        </article>
      </div>
    </section>

  <section class="content container">
      <h2>About this task</h2>
      <p>This page demonstrates the points from the uploaded task PDF: use media queries (max-width: 768px), stack columns, reduce font sizes and avoid fixed widths. (See task PDF for full hints.)</p>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container">
      <p>© <span id="year"></span> MyBrand · Made responsive</p>
    </div>
  </footer>

  <script>
    document.addEventListener('DOMContentLoaded', function () {
      const btn = document.querySelector('.nav-toggle');
      const nav = document.getElementById('main-nav');

      btn.addEventListener('click', () => {
        const expanded = btn.getAttribute('aria-expanded') === 'true';
        btn.setAttribute('aria-expanded', String(!expanded));
        nav.classList.toggle('open');
      });

      document.getElementById('year').textContent = new Date().getFullYear();
    });
  </script>
</body>
</html>

/* Mobile-first base styles */
:root{
  --container-padding: 1rem;
  --max-width: 1100px;
  --accent: #2563eb;
  --muted: #666;
  --radius: 12px;
  font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
}

*{box-sizing:border-box}
html,body{height:100%}
body{
  margin:0;
  line-height:1.45;
  color:#111;
  -webkit-font-smoothing:antialiased;
  -moz-osx-font-smoothing:grayscale;
}

/* layout helpers */
.container{
  width:100%;
  max-width:var(--max-width);
  padding-left:var(--container-padding);
  padding-right:var(--container-padding);
  margin-left:auto;
  margin-right:auto;
}

/* header */
.site-header{
  background:#fff;
  border-bottom:1px solid #eee;
  position:sticky;
  top:0;
  z-index:20;
}
.header-inner{
  display:flex;
  align-items:center;
  gap:1rem;
  padding:0.75rem 0;
}
.brand .logo{
  font-weight:700;
  text-decoration:none;
  color:var(--accent);
  font-size:1.1rem;
}

/* nav (mobile first: hidden behind toggle) */
.nav{
  display:none;
  width:100%;
}
.nav.open{ display:block; }
.nav-list{
  list-style:none;
  margin:0;
  padding:0.5rem 0;
  display:flex;
  flex-direction:column;
  gap:0.25rem;
}
.nav-list a{
  text-decoration:none;
  padding:0.5rem 0.5rem;
  display:block;
  color:#111;
  border-radius:8px;
}
.nav-list a:hover{ background:#f3f4f6; }

/* toggle button */
.nav-toggle{
  margin-left:auto;
  background:transparent;
  border:1px solid #ddd;
  padding:0.4rem 0.6rem;
  border-radius:8px;
  font-size:1rem;
}

/* hero */
.hero{
  padding:1.25rem 0;
  background:linear-gradient(180deg,#fbfdff 0%, #fff 100%);
}
.hero-inner{
  display:flex;
  gap:1rem;
  align-items:center;
  flex-direction:column; /* stack on mobile */
}
.hero-content{ max-width:50ch; }
.hero-content h1{ margin:0 0 0.5rem; font-size:1.6rem; }
.hero-content p{ margin:0 0 1rem; color:var(--muted); }

/* image */
.hero-image img{
  max-width:100%;
  height:auto;
  display:block;
  border-radius:var(--radius);
  box-shadow: 0 6px 18px rgba(16,24,40,0.06);
}

/* features grid (mobile stacked) */
.features{ padding:1rem 0; }
.grid{
  display:grid;
  gap:1rem;
  grid-template-columns: 1fr;
}
.card{
  padding:0.9rem;
  border-radius:12px;
  background:#fff;
  box-shadow:0 6px 18px rgba(16,24,40,0.03);
}
.card h3{ margin:0 0 0.5rem; }

/* content block */
.content{ padding:1rem 0 3rem; }
.btn{
  display:inline-block;
  text-decoration:none;
  padding:0.6rem 0.9rem;
  border-radius:10px;
  background:var(--accent);
  color:#fff;
  font-weight:600;
}

/* footer */
.site-footer{
  border-top:1px solid #eee;
  padding:1rem 0;
  text-align:center;
  color:var(--muted);
}

/* Accessibility helper */
.sr-only{
  position:absolute;
  width:1px;height:1px;
  padding:0;margin:-1px;overflow:hidden;clip:rect(0,0,0,0);white-space:nowrap;border:0;
}

/* --------------------------------
   Media query for wider screens
   (desktop styles applied at min-width:769px)
   --------------------------------*/
@media (min-width: 769px) {
  .nav{ display:block !important; }
  .nav-list{
    flex-direction:row;
    gap:0.5rem;
    align-items:center;
  }
  .nav-toggle{ display:none; }

  .hero-inner{
    flex-direction:row; /* side-by-side on desktop */
    align-items:center;
  }

  .grid{ grid-template-columns: repeat(3,1fr); }
  .hero-content h1{ font-size:2rem; }
}.... to give a readme file in this code

Here’s a comprehensive README for your responsive HTML and CSS demo, tailored for clarity and practical use. This README explains the project structure, usage, customization, and links responsive practices directly to your code and industry best practices[1][3][5][9].

***

# README — Responsive Demo (Mobile Friendly)

## Overview

This project showcases a responsive, mobile-first web page using HTML, CSS, and a touch of vanilla JavaScript. The layout automatically adapts and looks good across smartphones, tablets, and desktop screens. Core techniques include flexible grids, fluid images, and CSS media queries.

## Features

- *Mobile-first design*: Layout stacks naturally on small screens, and shifts to multi-column format on larger screens.
- *Responsive navigation*: A navigation menu toggles on mobile via a button (☰) and is always visible on desktop.
- *Flexible containers*: Grid and Flexbox ensure columns and cards adapt to device width.
- *Scalable images*: Images fit their containers without overflow.
- *Accessible navigation*: ARIA attributes and logical element order support keyboard and screen readers.
- *Sticky header & footer*: Header stays at the top, footer at the bottom.
- *Media Queries*: Styles switch at 768px breakpoint for desktop layouts.

## Files

- index.html — Main HTML file defining structure, navigation, content, and footer.
- style.css — All core styles, including responsive grid, font scaling, breakpoints, and navigation behavior.
- Optionally, place images in an assets/ (or use external links as in the demo).

## Usage

1. *Clone or download* the files to your project directory.
2. Open index.html directly in a browser, or serve with a simple HTTP server.
3. Adjust and expand sections (features, content, etc.) as needed — all structure is customizable.

## How It Works

- *Base styles* use flexible units (%, rem) for sizing and spacing.
- The .container class centers content, adds padding for readability.
- The navigation is hidden on mobile and revealed by tapping the toggle button; on desktop, it’s shown inline.
- The .grid class stacks cards on mobile, shows three columns on desktop.
- Images use max-width: 100% and height: auto so they never overflow their sections.
- The main responsive breakpoint is at 769px (using @media (min-width: 769px)).

## Accessibility

- The navigation toggle includes aria-expanded and aria-controls to announce its state to assistive tech.
- .sr-only class visually hides accessibility text but keeps it readable by screen readers.
- Logical heading structure and descriptive button labels maintain clarity.

## Customization Tips

- To change colors, edit CSS variables in :root.
- Adjust breakpoints or grid columns as needed (increase for more device sizes).
- Add more navigation items or sections as your project grows.
- Replace the demo image with your own and update the alt text for accessibility.

## Best Practices Reference

- Use *fluid grids, **flex layouts, and **relative units*, not fixed pixel widths[1][3][9].
- Optimize *images* using max-width and responsive srcsets when possible[9].
- Set *breakpoints* at typical device sizes: mobile (up to 768px), tablet (769-1024px), desktop (1200px+)[3][9].
- *Test across devices* and browsers regularly for consistency[7][3].
- Keep important content prominent and accessible; remove clutter for smaller screens[1].

## Running and Testing

- Open console/dev tools and resize the browser to see navigation punch in and grid cards stack.
- Try on mobile, tablet, and desktop to ensure everything remains readable and usable.
- Use accessibility audit tools and emulators to verify best practices are met.

  OUTPUT:
  ![Uploading Screenshot 2025-11-19 184204.png…]()


