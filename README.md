# ReDi React Projects

This repository contains a collection of React exercises and applications created during the ReDi School Full-Stack Bootcamp. The projects progress from a basic React component setup to a responsive e-commerce experience with TypeScript, routing, API data, reusable components, and centralized state management.

## Projects

### 1. Blue Kiosk — E-commerce store

**Location:** [`my-store/`](./my-store/)

Blue Kiosk is the most complete application in this repository. It is a responsive store built with React 19, TypeScript, Vite, Tailwind CSS, and React Router.

The application loads product data from the [Fake Store API](https://fakestoreapi.com/) and provides:

- A welcoming home page
- A product catalogue with loading and error states
- Text search across product titles
- Category filtering
- Dynamic product-detail routes using product IDs
- A shopping cart with quantity controls
- Add, remove, and clear-cart actions
- Live cart item and subtotal totals
- Empty-cart messaging
- Confetti feedback when a product is added
- Responsive layouts built with Tailwind CSS

State is shared through a custom `CartContext` and `useCart` hook. Product and cart item types are defined in TypeScript components, while routing is handled by React Router.

**Main technologies**

- React 19
- TypeScript
- Vite
- React Router
- Tailwind CSS 4
- Lucide React icons
- Canvas Confetti
- Fake Store API

**Run locally**

```bash
cd my-store
npm install
npm run dev
```

Vite will print the local development URL in the terminal.

**Other commands**

```bash
npm run build    # Create a production build
npm run preview  # Preview the production build
npm run lint     # Run Oxlint
```

### 2. Fast React Pizza — Pizza menu

**Location:** [`pizza-menu/`](./pizza-menu/)

Fast React Pizza is an introductory React exercise based on a restaurant menu. It demonstrates component composition, JavaScript arrays, props, list rendering, conditional rendering, and the use of the current time to control UI content.

The menu includes:

- A restaurant header
- A list of pizza items with images and ingredients
- Individual prices and sold-out states
- Conditional rendering when no menu items are available
- An opening-hours message and order call-to-action
- Dynamic open/closed behavior based on the local hour

The pizzas are defined as data objects and rendered with the `.map()` method. The application uses `react-scripts` and is the CRA-style portion of the bootcamp exercises.

**Main technologies**

- React 19
- Create React App (`react-scripts`)
- JavaScript
- CSS

**Run locally**

```bash
cd pizza-menu
npm install
npm start
```

The development server is available at `http://localhost:3000` unless that port is already in use.

**Other commands**

```bash
npm test
npm run build
npm run eject
```

### 3. Steps — React starter exercise

**Location:** [`steps/`](./steps/)

This folder is a small React starter exercise. At present, it renders a simple “Hello React!” component and provides the standard Create React App structure for experimenting with component state and UI behavior.

It is intended as a lightweight place for following early bootcamp exercises, such as:

- Rendering components
- Working with JSX
- Adding state
- Handling button interactions
- Practicing conditional rendering
- Building a guided step-by-step interface

**Main technologies**

- React 19
- Create React App (`react-scripts`)
- JavaScript
- CSS

**Run locally**

```bash
cd steps
npm install
npm start
```

**Other commands**

```bash
npm test
npm run build
npm run eject
```

## Repository structure

```text
reDi-react-projects/
├── my-store/      # TypeScript/Vite e-commerce application
├── pizza-menu/    # React restaurant menu exercise
├── steps/         # Minimal React exercise starter
└── README.md      # Repository overview
```

Each project is independent and has its own `package.json` and dependency lock file. Run the commands inside the project folder you want to work on.

## Requirements

- Node.js
- npm

Package versions and scripts are managed separately in each project's `package.json`.

## Getting started

Clone the repository, enter the project folder you want to run, install its dependencies, and start the development server:

```bash
git clone <repository-url>
cd reDi-react-projects
cd my-store       # or pizza-menu, or steps
npm install
npm run dev       # my-store
# npm start       # pizza-menu or steps
```

## Learning topics represented

Across the projects, this repository demonstrates:

- React components and JSX
- Props and typed component properties
- State and derived values
- Event handling
- Conditional rendering
- Rendering arrays with `.map()`
- React Context for shared state
- React Router for page and detail navigation
- API requests and loading/error handling
- TypeScript with React
- Component composition and reusable UI
- Tailwind CSS and traditional CSS styling
- Vite and Create React App workflows
