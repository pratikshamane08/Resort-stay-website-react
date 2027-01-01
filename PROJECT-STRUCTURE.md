# Project structure guide

```text
luxury-stay-template/
├── public/
│   ├── images/
│   │   ├── hero/
│   │   ├── properties/
│   │   ├── rooms/
│   │   ├── experiences/
│   │   ├── dining/
│   │   ├── gallery/
│   │   └── about/
│   └── videos/
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── common/       # Buttons, headings, reveal wrappers, loaders
│   │   ├── layout/       # Navbar, footer and shared page shell
│   │   ├── home/         # Homepage sections
│   │   ├── property/     # Property cards, filters and detail modules
│   │   ├── booking/      # Enquiry form and guest/date controls
│   │   ├── gallery/      # Gallery grid and lightbox
│   │   └── sections/     # Shared FAQ, testimonials, CTA sections
│   ├── pages/            # Route-level pages
│   ├── data/             # Editable property, gallery and FAQ content
│   ├── hooks/            # Reusable React hooks
│   ├── animations/       # GSAP timelines and scroll animations (later phase)
│   ├── context/          # Shared booking state (when needed)
│   ├── config/           # Business name, contact details and site settings
│   ├── styles/           # Global styles, tokens and responsive rules
│   ├── App.jsx
│   └── main.jsx
├── index.html
├── package.json
└── vite.config.js
```

## Where to customize later
- `src/config/siteConfig.js`: brand name, tagline and navigation.
- `src/config/contactConfig.js`: WhatsApp number and contact details.
- `src/data/properties.js`: property listing content.
- `public/images/`: replace the sample remote image URLs with your own optimized images.

## Why these folders exist
- **components:** small reusable interface pieces.
- **pages:** complete screens connected to URLs.
- **data:** content kept separate from design.
- **config:** business-specific settings in one place.
- **styles:** consistent colors, spacing, typography and responsive behaviour.
- **animations:** animation code kept separate so it does not become mixed into page content.
