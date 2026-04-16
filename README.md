# SmileCare Dental Clinic Website

A modern, responsive single-page website for SmileCare Dental Clinic in South Delhi.

## Features

- **Responsive Design**: Fully responsive layout that works on desktop, tablet, and mobile devices
- **Sticky Navigation**: Fixed navbar with smooth scroll to sections
- **Mobile Menu**: Hamburger menu for mobile devices
- **Service Cards**: Interactive cards showcasing dental services with hover effects
- **Image Gallery**: Clinic photos grid with hover animations
- **Patient Testimonials**: Review section with star ratings
- **Contact Information**: Address, phone, timings, and embedded Google Maps
- **Floating WhatsApp Button**: Animated CTA button for quick appointment booking
- **Click-to-Call**: Phone number links for direct calling

## Tech Stack

- **HTML5**: Semantic markup
- **Tailwind CSS**: Utility-first CSS framework via CDN
- **Custom CSS**: Additional animations and component styles
- **Vanilla JavaScript**: No frameworks, lightweight interactions
- **Google Fonts**: Inter font family

## Project Structure

```
demo-clinic-website/
├── index.html          # Main HTML file
├── css/
│   └── style.css       # Custom styles and animations
├── js/
│   └── main.js         # Navbar scroll, smooth scroll, mobile menu
└── README.md           # Project documentation
```

## Sections

1. **Hero**: Welcome message with CTAs (WhatsApp, Call)
2. **About**: Dentist profile with experience highlights
3. **Services**: 6 service cards (Root Canal, Cleaning, Braces, Implants, Whitening, Extraction)
4. **Gallery**: 6 clinic images
5. **Testimonials**: 3 patient reviews
6. **Contact**: Address, phone, timings, Google Maps embed
7. **Footer**: Copyright and location

## Local Development

Simply open `index.html` in a browser, or use a local server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js (npx)
npx serve

# Using PHP
php -S localhost:8000
```

Then navigate to `http://localhost:8000`

## Customization

### Update Contact Details
Edit `index.html`:
- Phone number: Search for `+919876543210`
- Address: Search for `Defence Colony`
- Google Maps: Update the `iframe` src with your location

### Update WhatsApp Number
Replace `919876543210` in all `wa.me` links with your number (include country code, no + symbol).

### Change Colors
Modify Tailwind classes or update custom styles in `css/style.css`.

### Add/Remove Services
Edit the service cards grid in the Services section of `index.html`.

## Performance

- No external JavaScript frameworks
- Tailwind CSS loaded via CDN
- Images loaded from Unsplash (optimized URLs)
- Minimal custom CSS (~90 lines)
- Lightweight JS (~60 lines)

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Link Of Website

- https://23csu117.github.io/DEMO-WEBSITE/

## License

This project is open source and available for personal and commercial use.
