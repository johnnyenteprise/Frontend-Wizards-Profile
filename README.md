# Frontend Wizards - Stage 1B: Profile Card

A fully accessible, responsive user profile card component with live time updates, social links, hobbies, and dislikes.

## Features

✅ **Testable** - All required `data-testid` attributes for automated tests
✅ **Accessible** - WCAG AA compliant, keyboard navigable
✅ **Responsive** - Works seamlessly from 320px to 1200px
✅ **Live Updates** - Time updates every 500ms in milliseconds
✅ **Semantic HTML** - Proper `<article>`, `<figure>`, `<nav>`, `<section>` tags

## Required Test IDs

- `test-profile-card` - Root card container
- `test-user-name` - User name (h1)
- `test-user-bio` - Biography paragraph
- `test-user-time` - Current time in milliseconds (live updated)
- `test-user-avatar` - Profile image (figure)
- `test-user-social-links` - Social links navigation
- `test-user-social-twitter` - Twitter link
- `test-user-social-linkedin` - LinkedIn link
- `test-user-social-github` - GitHub link
- `test-user-hobbies` - Hobbies list
- `test-user-dislikes` - Dislikes list

## Profile Information

**Name:** Asein Uduehi

**Bio:** Software Engineer (Frontend & PHP) | C# & Razor Pages | Crafting Responsive Web Application with PHP, MySQL, Bootstrap & JS | Open to Remote, Freelance & Internship Roles

**Avatar:** Profile picture with accessible alt text

**Hobbies:**
- Coding side projects
- Basketball
- Contributing to open source
- Attending tech meetups

**Dislikes:**
- Poor accessibility
- Unmaintained code
- No documentation
- Unresponsive design
- Lack of fellowships

**Social Links:**
- Twitter: https://twitter.com/jaycoat7
- LinkedIn: https://linkedin.com/in/uduehi-asein-5883b42bb
- GitHub: https://github.com/johnnyenterprise

## Accessibility Features

- ✓ Semantic HTML elements (article, figure, nav, section, h1, ul/li)
- ✓ Proper `aria-label` on all interactive elements
- ✓ `aria-live="polite"` on time updates
- ✓ Meaningful alt text for avatar image
- ✓ Visible focus styles for keyboard navigation
- ✓ WCAG AA color contrast compliant
- ✓ Full keyboard navigation (Tab through all links)
- ✓ Links open in new tab with `rel="noopener noreferrer"`

## Responsiveness

- **320px** (Ultra-mobile): Optimized for smallest screens
- **480px** (Mobile): Full-width, stacked layout
- **600px** (Tablet): Comfortable spacing, 2-column hobby/dislike section
- **1200px+** (Desktop): Max-width 600px, optimal layout

No horizontal overflow at any breakpoint.

## Time Updates

- **Initial value:** `Date.now()` at page load (milliseconds)
- **Update frequency:** Every 500ms
- **Display format:** Raw milliseconds (e.g., `1713283200000`)
- **Accessibility:** Live region with `aria-live="polite"`

## Files

- `profile.html` - Complete profile card component (HTML/CSS/JavaScript)
- `img/AseinUduehi.jpg.jpg` - Profile avatar image
- `README.md` - This documentation

## Browser Support

- ✅ Chrome/Edge 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Mobile browsers

## Local Usage

Simply open `profile.html` in any modern web browser.

## Live Deployment

Deployed on Netlify: https://frontend-wizards-profile.netlify.app/

---

Built with accessibility-first principles. Every element is testable, every interaction is keyboard-accessible, and every visual indicator has an accessible label.
