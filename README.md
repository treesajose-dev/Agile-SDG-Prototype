# MoodCanvas 🎨

A beautiful, calm mental wellness tracking website that allows users to express their emotions through text and color-based mood selection. Built with **HTML and CSS only** - no JavaScript required.

![MoodCanvas](https://img.shields.io/badge/HTML-CSS-blue?style=for-the-badge)
![Responsive](https://img.shields.io/badge/Responsive-Yes-green?style=for-the-badge)
![No JS](https://img.shields.io/badge/JavaScript-None-red?style=for-the-badge)

## ✨ Features

### 🎯 Core Functionality
- **Emotion Tracking**: Express feelings through text and color-based mood selection
- **9 Mood States**: Extremely Happy, Happy, Calm, Neutral, Tired, Sad, Extremely Sad, Depressed, Stressed/Anxious
- **Visual Dashboards**: Weekly, monthly, and yearly emotional overview
- **Timeline History**: Complete record of emotional entries with timestamps
- **Trend Analysis**: Visual representations of emotional patterns

### 🎨 Design Highlights
- **Pastel Color Palette**: Soft, calming colors throughout
- **Soft Gradients**: Beautiful gradient backgrounds on every page
- **Rounded Corners**: Card-based layout with smooth edges
- **Responsive Design**: Works perfectly on mobile and desktop
- **Theme Toggle**: Light/dark theme button (visual mockup)
- **Accessibility**: High contrast, clear labels, keyboard-friendly

### 📄 Pages Included
1. **Landing Page** (`index.html`) - Welcoming hero, motivational quotes, CTAs
2. **Login** (`login.html`) - Simple, supportive login form
3. **Register** (`register.html`) - User-friendly registration
4. **Emotion Entry** (`emotion-entry.html`) - Daily mood tracking with 9 color circles
5. **Dashboard** (`dashboard.html`) - Overview cards and recent entries timeline
6. **Trends** (`trends.html`) - Weekly, monthly, yearly visualizations
7. **History** (`history.html`) - Complete entry history with filters
8. **Admin** (`admin.html`) - System statistics and management

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No server or build tools required!

### Installation

1. **Clone or download** this repository
2. **Open** `index.html` in your web browser
3. **That's it!** No installation, no dependencies, no build process.

```bash
# If using git
git clone <repository-url>
cd MoodCanvas

# Open in browser
start index.html  # Windows
open index.html   # macOS
xdg-open index.html  # Linux
```

## 📁 Project Structure

```
MoodCanvas/
├── index.html           # Landing page
├── login.html           # Login page
├── register.html        # Registration page
├── emotion-entry.html   # Daily mood entry
├── dashboard.html       # User dashboard
├── trends.html          # Emotional trends
├── history.html         # Entry history
├── admin.html           # Admin dashboard
├── styles.css           # Global stylesheet
└── README.md            # This file
```

## 🎨 Design System

### Color Palette
- **Primary**: `#B4A7D6` (Soft Purple)
- **Secondary**: `#FFD4E5` (Pastel Pink)
- **Accent**: `#B5E7E3` (Mint Green)

### Mood Colors
- 🌟 Extremely Happy: `#FFE66D`
- 😊 Happy: `#FFB347`
- 😌 Calm: `#B5E7E3`
- 😐 Neutral: `#D4D4D4`
- 😴 Tired: `#C7B8EA`
- 😢 Sad: `#A8C8E1`
- 😞 Extremely Sad: `#8BA3C7`
- 😔 Depressed: `#7B8FA3`
- 😰 Stressed/Anxious: `#FFB4B4`

### Typography
- **Primary Font**: Outfit (Google Fonts)
- **Secondary Font**: Inter (Google Fonts)

## 🌐 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers

## 📱 Responsive Breakpoints

- **Desktop**: 1024px and above
- **Tablet**: 768px - 1023px
- **Mobile**: Below 768px

## ♿ Accessibility Features

- High contrast text for readability
- Text labels alongside color indicators
- Clear visual hierarchy
- Keyboard navigation support (`:focus-visible` states)
- Semantic HTML structure
- ARIA labels on interactive elements
- Respects `prefers-reduced-motion`
- Supports `prefers-contrast: high`

## 🎯 Key Components

### Mood Selection
Interactive CSS-only mood circles that show labels on hover/focus. Uses radio buttons with custom styling for visual-only selection states.

### Dashboard Cards
Card-based layout with:
- Weekly mood grids (7 days)
- Monthly mood grids (31 days)
- Yearly mood distribution
- Timeline of recent entries

### Trends Visualization
- Frequency bar charts (CSS-only)
- Calendar grid layouts
- Progress bars for mood breakdown
- Statistical insights

## ⚠️ Important Notes

- **No Medical Advice**: MoodCanvas is a wellness tracking tool and does not provide medical diagnosis or treatment
- **No JavaScript**: All interactions are visual mockups using CSS (`:hover`, `:focus`, `:checked`)
- **No Backend**: All data shown is static placeholder content
- **No Real Functionality**: Forms don't submit, filters don't work - this is a UI mockup

## 🎓 Educational Purpose

This project demonstrates:
- Advanced CSS techniques (Grid, Flexbox, Custom Properties)
- Responsive design principles
- Accessibility best practices
- Design system implementation
- HTML/CSS-only interactivity

## 📝 Customization

### Changing Colors
Edit the CSS custom properties in `styles.css`:
```css
:root {
  --color-primary: #B4A7D6;
  --color-secondary: #FFD4E5;
  /* ... more colors */
}
```

### Adding Content
All content is in the HTML files. Simply edit the text, quotes, or add more entries to the timelines.

### Modifying Layout
The design uses CSS Grid and Flexbox. Adjust grid columns, gaps, and spacing using the utility classes or custom properties.

## 🤝 Contributing

This is a static HTML/CSS project. Feel free to:
- Improve accessibility
- Add more visual states
- Enhance responsive design
- Create additional color themes
- Improve documentation

## 📄 License

This project is open source and available for educational purposes.

## 🙏 Acknowledgments

- Google Fonts for Outfit and Inter typefaces
- Design inspired by modern wellness applications
- Color palette chosen for calming, supportive aesthetics

## 📧 Support

If you're experiencing a mental health crisis, please contact:
- **National Crisis Hotline**: Available in your region
- **Healthcare Professional**: Consult with a licensed therapist
- **Emergency Services**: Call emergency services if in immediate danger

---

**Remember**: Your feelings are valid, and taking time to understand your emotions is an act of self-care. 💜

Made with care for emotional wellness | 2026
