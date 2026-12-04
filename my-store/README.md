# BlueKiosk Store

BlueKiosk is a responsive React e-commerce storefront that fetches products from the [Fake Store API](https://fakestoreapi.com/) and provides a simple in-memory shopping cart experience.

[View the live project](https://redi-react-projects-bf5hif1ld-acme-85c01.vercel.app/products)

## Screenshots

### Home

![BlueKiosk home page](docs/screenshots/home.png)

### Products

![BlueKiosk products page](docs/screenshots/products.png)

### Product Details

![BlueKiosk product details page](docs/screenshots/product-details.png)

### Shopping Cart

![BlueKiosk shopping cart](docs/screenshots/cart.png)

## Features

- Browse products from the Fake Store API
- Search products by title
- Filter products by category
- View individual product details
- Add products to a shopping cart
- Increase or decrease item quantities
- Remove individual items or clear the entire cart
- View the cart item count and subtotal
- Responsive layouts styled with Tailwind CSS
- Confetti feedback when a product is added to the cart

## Pages

| Route | Description |
| --- | --- |
| `/` | Store welcome page |
| `/products` | Product search and category browser |
| `/products/:id` | Product details page |
| `/cart` | Shopping cart and subtotal summary |

## Tech Stack

- React
- React Router
- TypeScript
- Vite
- Tailwind CSS
- Lucide React
- Canvas Confetti
- Oxlint

## Prerequisites

- Node.js
- npm

Use a current Node.js LTS release. An internet connection is required because product data is loaded from the Fake Store API.

## Run Locally

1. Clone the repository and open the project directory:

```bash
git clone <repository-url>
cd reDi-react-projects/my-store
```

2. Install dependencies:

```bash
npm install
```

3. Start the development server:

```bash
npm run dev
```

4. Open the local URL printed by Vite in your browser, usually `http://localhost:5173`.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run Oxlint |

## Project Structure

```text
src/
  components/       Shared header, footer, product card, and cart item components
  context/          Shopping cart state and context provider
  pages/            Home, product list, product details, and cart pages
  App.tsx           Application routes and page layout
  main.jsx          React entry point and context setup
  index.css         Global styles
```

## Data and State

Product data is fetched directly from `https://fakestoreapi.com/products`. The cart is managed with React Context and local component state. Cart contents are kept for the current browser session and are reset when the page reloads.
