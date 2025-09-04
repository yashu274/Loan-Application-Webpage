# HyperVerge Lending - Loan Application Demo

This is a simple React-based demo for a loan application flow, styled with Bootstrap and custom CSS. The app allows users to fill out a multi-step loan application form and see a confirmation screen upon submission.

## Features

- Home screen with branding and call-to-action
- Multi-step loan application form (name, phone, amount, purpose, confirmation)
- Progress bar for form steps
- Success screen after submission
- Responsive and modern UI using Bootstrap 5

## Getting Started

### Prerequisites

- [Live Server extension](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) for VS Code **or** any static HTTP server

### Running the App

1. **Clone or download this repository.**
2. **Open the folder in VS Code.**
3. **Start Live Server** (right-click `index.html` and select "Open with Live Server").
   - The server will run on port `5502` as configured in `.vscode/settings.json`.
4. **Alternatively**, open `index.html` directly in your browser (some features may require HTTP).

## File Structure

- `index.html` - Main HTML file containing all React code and styles.
- `.vscode/settings.json` - VS Code settings for Live Server port.

## Tech Stack

- [React 18 (via CDN, UMD build)](https://react.dev/)
- [Bootstrap 5](https://getbootstrap.com/)
- [Babel Standalone](https://babeljs.io/docs/babel-standalone) (for JSX in browser)

## Customization

- Update styles in the `<style>` tag in `index.html`.
- Modify form fields or steps in the React code inside the `<script type="text/babel">` block.

## License

This project is for demo purposes only.
