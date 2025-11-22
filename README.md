# Newsletter Sign-up Form with Success Message

A responsive newsletter sign-up form built with HTML, CSS, and JavaScript. Features email validation, error handling, and a success confirmation screen.

## Features

- Email validation with real-time feedback
- Error state display for invalid emails
- Success message with user's email confirmation
- Fully responsive design (desktop, tablet, mobile)
- Smooth transitions and hover effects
- Keyboard accessibility support

## Technologies Used

- HTML5
- CSS3 (with CSS custom properties)
- Vanilla JavaScript
- Google Fonts (Roboto)

## Design Specifications

### Layout Breakpoints

- Desktop: 1440px
- Tablet: 900px
- Mobile: 768px
- Small Mobile: 375px

### Color Palette

- Primary Red: `hsl(4, 100%, 67%)`
- Dark Blue: `hsl(234, 29%, 20%)`
- Charcoal Blue: `hsl(235, 18%, 26%)`
- Grey: `hsl(231, 7%, 60%)`
- White: `hsl(0, 0%, 100%)`

### Typography

- Font Family: Roboto
- Font Weights: 400 (Regular), 700 (Bold)
- Base Font Size: 16px

## File Structure

```
├── index.html          # Main HTML structure
├── style.css           # Styling and responsive design
├── script.js           # Form validation and interaction logic
├── assets/
│   ├── images/         # Icons and illustrations
│   └── fonts/          # Font files
└── design/             # Design reference files
```

## How It Works

### Form Validation

The form validates email addresses using a regular expression pattern that checks for proper email format (`user@domain.com`). Invalid submissions trigger an error state with visual feedback.

### User Flow

1. User enters email address
2. Form validates on submission
3. If valid: Success screen displays with confirmation message
4. If invalid: Error message appears with red styling
5. User can dismiss success message to return to form

### Responsive Behavior

- **Desktop**: Two-column layout with illustration on right
- **Tablet**: Optimized spacing with tablet-specific illustration
- **Mobile**: Single-column layout with mobile illustration on top

## Browser Support

Works on all modern browsers that support:
- CSS Grid and Flexbox
- CSS Custom Properties
- ES6 JavaScript

## Setup

1. Clone or download the repository
2. Open `index.html` in your web browser
3. No build process or dependencies required

## Accessibility

- Semantic HTML5 elements
- ARIA labels and roles
- Keyboard navigation support
- Focus states for interactive elements
- Error messages with `role="alert"`

## Credits

Design challenge from Frontend Mentor
