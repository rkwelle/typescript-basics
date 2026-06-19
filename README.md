# TypeScript Basics

TypeScript learning exercise covering interfaces, classes, type annotations, functions, and Google Maps API integration.

This project covers the fundamentals of TypeScript, including:

- Type annotations
- Interfaces
- Classes
- Functions
- Objects
- Arrays
- Tuples
- TypeScript tooling

## Prerequisites

- Node.js
- npm
- Google Maps API Key (for map-related exercises)

Verify Node.js is installed:

```bash
node -v
```

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/typescript-basics.git
cd typescript-basics
```

Install dependencies:

```bash
npm install
```

## Google Maps API Setup

Some examples in this project use the Google Maps JavaScript API.

1. Create a Google Cloud project.
2. Enable the Maps JavaScript API.
3. Generate an API key.
4. Open `index.html`.
5. Replace the placeholder value below with your API key:

```html
<script src="https://maps.googleapis.com/maps/api/js?key=<GOOGLE_MAPS_API_KEY>&callback=Function.prototype"></script>
```

Example:

```html
<script src="https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY_HERE&callback=Function.prototype"></script>
```

> **Important:** Never commit your actual API key to source control.

## Running the Project

This project uses Parcel to bundle and serve the TypeScript code.

Start the development server:

```bash
npm start
```

or

```bash
npx parcel index.html
```

Parcel will start a local development server and provide a URL where you can view the application.

## Package Scripts

```json
{
  "scripts": {
    "start": "parcel index.html"
  }
}
```

## Project Structure

```text
typescript-basics/
│
├── index.html
├── src/
│   └── *.ts
├── package.json
├── tsconfig.json
└── README.md
```
