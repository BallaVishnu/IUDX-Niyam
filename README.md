# Legal Compass - README

## Overview

Legal Compass is an interactive web-based legal compliance guide that provides step-by-step instructions for common legal tasks across different jurisdictions. It's designed to help individuals and small business owners understand their legal requirements without needing to consult an attorney for basic guidance.

## Features

- **Legal Use Cases**: Car purchase, business registration, property rental, employee hiring, freelancing, marriage registration, shop licensing, import-export, inheritance, and divorce
- **Multi-Jurisdiction Support**: Currently supports India (full) with UK and US stubs for future expansion
- **Clean, Minimal UI**: Flat design with intuitive dropdowns for easy navigation
- **Categorized Information**: Requirements organized by type (Info, Warning, Success) with visual indicators
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices

## How to Use

1. Select your country from the "Select Your Country" dropdown
2. Choose a use case from the "What do you need to do?" dropdown
3. Results display instantly with step-by-step requirements for that legal task
4. Each requirement is marked with a checkmark (✓) for easy tracking

## Technology Stack

- **HTML5** - Semantic markup
- **CSS3** - Flat design with CSS variables for theming
- **Vanilla JavaScript** - No dependencies, lightweight (~20KB)
- **Database**: JSON object structure for legal information

## Content Structure

```
legalDatabase
└── jurisdiction (india, uk, us)
    └── useCase (car-purchase, business-registration, etc.)
        └── laws[] (array of requirement cards)
            ├── title, description, icon
            ├── type (info, warning, success)
            └── requirements[] (checklist items)
```

## Code Assessment

The codebase demonstrates a **clean, modular architecture well-suited for educational and reference purposes**. The implementation uses a straightforward nested JSON database structure that makes it easy to understand legal workflows at a glance—each use case is self-contained with title, description, and categorized requirements. The CSS variable system provides semantic color coding (info=blue, warning=orange, success=green) that enhances visual hierarchy and UX. For production use, refactoring the database into a separate JSON file and implementing proper data validation would strengthen the tool. Overall, it's a solid proof-of-concept that effectively demonstrates legal compliance mapping with a user-friendly interface.

## Disclaimer

This tool provides general legal information only and is not a substitute for professional legal advice. Always consult with a qualified legal professional for guidance tailored to your specific situation.

## Future Enhancements

- Add search functionality and use NLP and other backend API's to actually filter the laws.
- PDF export for requirements
