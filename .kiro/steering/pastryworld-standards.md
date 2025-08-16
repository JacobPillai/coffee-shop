# PastryWorld Website Development Standards

## Code Quality Standards

### HTML Standards
- Use semantic HTML5 elements (nav, main, section, article, aside, header, footer)
- Maintain proper heading hierarchy (h1 → h2 → h3, no skipping levels)
- All images must have descriptive alt attributes (empty alt="" only for decorative images)
- Form inputs must have associated labels with matching id/for attributes
- Use meaningful class names following BEM methodology where applicable

### CSS Standards
- Maintain existing CSS custom properties (CSS variables) in :root
- Follow mobile-first responsive design approach
- Use consistent spacing units (rem/em preferred over px for scalability)
- Maintain existing color scheme and brand consistency
- Ensure minimum 4.5:1 color contrast ratio for accessibility

### JavaScript Standards
- Use modern ES6+ syntax
- Maintain existing event listener patterns
- Add error handling for user interactions
- Ensure keyboard accessibility for all interactive elements
- Use semantic variable and function names

## Accessibility Requirements
- All interactive elements must be keyboard accessible
- Form validation errors must be announced to screen readers
- Focus indicators must be visible and clear
- Color should not be the only way to convey information
- Text must be resizable up to 200% without horizontal scrolling

## SEO Requirements
- Each page must have unique, descriptive title tags
- Meta descriptions should be 150-160 characters
- Include structured data (JSON-LD) for business information
- Use proper heading hierarchy for content structure
- Optimize images with appropriate file sizes and formats

## Brand Consistency
- Maintain "PastryWorld" branding (one word, capital P and W)
- Use existing color palette: primary orange (#f2994a), secondary brown (#481911)
- Keep warm, welcoming tone in all content
- Maintain existing typography hierarchy (Noto Serif for headers, Poppins for body)

## Performance Standards
- Images should be optimized for web (consider WebP format)
- Minimize HTTP requests where possible
- Maintain existing responsive breakpoints
- Ensure fast loading times on mobile devices