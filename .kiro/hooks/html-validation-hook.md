---
name: "HTML Validation & Accessibility Check"
description: "Validates HTML and checks for accessibility issues when HTML files are saved"
trigger: "onSave"
filePattern: "*.html"
---

# HTML Validation & Accessibility Check Hook

## Purpose
This hook automatically validates HTML markup and checks for common accessibility issues whenever an HTML file is saved.

## Actions
1. **HTML Validation**: Check for proper HTML5 syntax and structure
2. **Accessibility Check**: Verify alt attributes, form labels, and heading hierarchy
3. **SEO Check**: Ensure meta tags and structured data are present
4. **Report Issues**: Provide actionable feedback for any problems found

## Validation Criteria
- All images have appropriate alt attributes
- Form inputs have associated labels
- Proper heading hierarchy (h1 → h2 → h3)
- Required meta tags are present
- Semantic HTML elements are used appropriately

## Output
The hook will provide a summary of:
- ✅ Validation passed items
- ⚠️ Warnings for minor issues
- ❌ Errors that need immediate attention
- 💡 Suggestions for improvements