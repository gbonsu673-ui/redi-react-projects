# Fast React Pizza Co.

Fast React Pizza Co. is a responsive single-page restaurant menu built with React and Create React App. The project introduces the fundamentals of React by displaying a small pizza menu as reusable components and changing the footer based on the restaurant's opening hours.

This is one of many personal introductory projects. It demonstrates how static data can be transformed into a polished interface with JSX, component composition, props, list rendering, conditional rendering, CSS, and the JavaScript `Date` object.

## Features

- Renders a restaurant header and menu from reusable React components
- Displays six pizza and bread dishes with names, ingredients, prices, and photographs
- Marks the sold-out Pizza Salamino with a grayscale image and a "SOLD OUT" label
- Uses `Array.map()` to generate menu items dynamically from `pizzaData`
- Uses conditional rendering to show the menu, an empty-menu fallback, and the order section
- Determines whether the restaurant is open by comparing the current hour with configured opening hours
- Displays an order call-to-action while open and an opening-hours message while closed
- Uses a warm cream, yellow, and charcoal visual theme
- Includes a bottom border and responsive two-column menu layout

## How it works

The application is defined in `src/index.js` and bootstrapped with `ReactDOM.createRoot()`. Strict Mode is enabled during development.

The `pizzaData` array acts as the application's data source. Each pizza object contains:

- `name`
- `ingredients`
- `price`
- `photoName`
- `soldOut`

The main components are:

- `App` - combines the header, menu, and footer
- `Header` - displays the "Fast React Pizza Co." title
- `Menu` - renders the menu description and pizza list
- `Pizza` - displays one dish, including its image, ingredients, price, and availability
- `Footer` - selects the open or closed presentation based on the local time
- `Order` - presents an order button and the restaurant's opening hours

The footer uses the current local hour. It compares `new Date().getHours()` with `openHour = 20` and `closeHour = 22`. If the current time is between those values, it renders the order component; otherwise, it shows a message with the opening hours.

## Project structure

```text
pizza-menu/
├── public/
│   ├── pizzas/
│   │   ├── focaccia.jpg
│   │   ├── margherita.jpg
│   │   ├── spinaci.jpg
│   │   ├── funghi.jpg
│   │   ├── salamino.jpg
│   │   └── prosciutto.jpg
│   └── index.html
├── screenshots/
│   └── home-page.png
├── src/
│   ├── index.js
│   └── index.css
├── package.json
└── README.md
```

## Technologies

- React 19
- React DOM
- Create React App / `react-scripts`
- JavaScript ES6+
- JSX
- CSS
- Google Fonts
- Testing Library dependencies
- Web Vitals

## React concepts demonstrated

- Functional components
- JSX markup
- Component composition
- Static and dynamic data
- Passing props
- Rendering lists with keys
- Conditional rendering
- Styling components with CSS classes
- Using ternary expressions
- Rendering sold-out item states
- Working with JavaScript objects and arrays
- Reading the user's local time
- React Strict Mode

## Getting started

### Requirements

- Node.js
- npm

### Installation

From the repository root:

```bash
cd pizza-menu
npm install
```

### Start the development server

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000) in a browser. The page reloads automatically when source files are changed.

## Available scripts

### `npm start`

Runs the application in development mode.

### `npm test`

Starts the interactive test runner.

### `npm run build`

Creates an optimized production build in the `build` folder.

### `npm run eject`

Ejects the Create React App configuration. This operation is irreversible and exposes the underlying build configuration.
