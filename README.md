# Bakery App

A simple bakery web app built with React and Bootstrap.  
Users can browse bakery products, choose quantities, and place an order.

![bakery shop](https://static.vecteezy.com/system/resources/previews/002/045/877/large_2x/fancy-bakery-shop-with-trees-and-bike-vector.jpg)

## ✨ Features
- Product listing with price and image
- Stock limits and disabled state for out-of-stock items
- Quantity selection per product
- Total order price calculation
- Success page after order
- Responsive design

## 🛠 Tech Stack
- React + Bootstrap 5
- Axios (or fetch)
- CSS Modules / SCSS (optional)

## 🚀 Run locally
```bash
npm install
npm start
```


# Implementation

## Overview
The project implements a fully functional single-page **Bakery App** built with React, allowing users to browse bakery products, select quantities, place orders, and view a success confirmation page.

### Key features:  
- Fetches and displays the full product list from the backend (`/api/storage`) with name, image, price, and stock availability.  
- Quantity selection via `+` and `−` buttons with validation to prevent selecting more than available stock or going below zero.  
- Automatic disabling of buttons when limits are reached or the product is out of stock.  
- Mute visual state with disabled interactions.  
- Real-time calculation of the total price of selected products.  
- Order button is not clickable if the cart is empty or an order is being processed.  
- Sends orders to the backend (`POST /api/order`) with error handling (e.g., stock quantity exceeded).  
- Redirects to a success page upon order completion, allowing users to place new orders.  
- Fully responsive UI styled according to the provided design using Bootstrap 5 and SCSS with a BEM naming convention.  
- Fixed header and footer with a scrollable product list in between.  
- Visual enhancements including shadows, gradients, and elevated UI elements for a modern look.  

## Project Structure & Module Overview

### `src/api`
- /axios.js - Axios instance with base URL, timeout, JSON headers, and response interceptor for unified error handling.
- /endpoints.js - API endpoint constants: `/storage`, `/order`.
- /http.js - HTTP helper with `get` and `post` methods, returning `{ ok, data }` or `{ ok, error }`, supports request cancellation.
- /storage/api.js- `fetchStorage()` – GET `/storage`, returns normalized result, supports cancellation.
- /orders/api.js - `createOrder(items)` – POST `/order` with `{ items }`, returns normalized result.

### `src/components`
- /CartSummary/CartSummary.jsx – Displays the order summary with total price and “Order” button; handles disabled/loading states.
- /CartSummary/CartSummary.scss – Styles for CartSummary component (layout, typography, button appearance).
- /CartSummary/index.js – Barrel file exporting CartSummary component.

- /ProductCard/ProductCard.jsx – Renders a product item with image, name, price, stock info, and quantity controls (`+`/`−` buttons with validation).
- /ProductCard/ProductCard.scss – Styles for ProductCard component (layout, spacing, disabled states).
- /ProductCard/index.js – Barrel file exporting ProductCard component.

### `src/config`
- /env.js – Environment configuration with API base URL (`API_URL`) and timeout (`API_TIMEOUT`), loaded from environment variables with default fallbacks.

### `src/constants`
- /routes.js – Application route constants: `/` (index page) and `/success` (order confirmation page).

### `src/hooks`
- /orders/useCreateOrder.js – Custom React hook to send an order request to the API (`POST /order`) and manage loading/error states.
- /orders/index.js – Barrel file exporting order-related hooks.

- /storage/useStorage.js – Custom React hook to fetch product storage data from the API (`GET /storage`) and manage loading/error states.
- /storage/index.js – Barrel file exporting storage-related hooks.

### `src/layout`
- /AppLayout.jsx – Main application layout component. Wraps all pages in a centered mobile frame (`mobile-frame`) inside a responsive container and renders child routes via React Router's `<Outlet />`.

### `src/pages`
- /IndexPage/IndexPage.jsx – Main page displaying the product list, handling quantity selection, total calculation, and order submission logic.
- /IndexPage/IndexPage.scss – Styles for IndexPage (layout, scrollable list, fixed footer).
- /IndexPage/index.js – Barrel file exporting IndexPage.

- /SuccessPage/SuccessPage.jsx – Order confirmation page with success message, illustration, and button to place another order.
- /SuccessPage/SuccessPage.scss – Styles for SuccessPage (flex layout with fixed header/footer and centered content).
- /SuccessPage/index.js – Barrel file exporting SuccessPage.

### `src/styles`
- /_variables.scss – SCSS variables for colors, gradients, and design tokens used across the app.
- /globals.scss – Global styles: base typography, background gradient, layout helpers (`app-shell`, `mobile-frame`, `page-layout`).

### `src/App.js`
Sets up application routing with React Router:
- Wraps all pages with `AppLayout`.
- Routes:
  - `/` → `IndexPage`
  - `/success` → `SuccessPage`

### `src/index.js`
Application entry point. Mounts the `App` component into the DOM.


## Notes
- Installed dependencies include:
  - **Styling:** `bootstrap`, `sass`
  - **API & HTTP:** `axios`,
  - **Development tools:** `prop-types`, `eslint`, `eslint-config-prettier`, `eslint-plugin-react`, `eslint-plugin-react-hooks`, `prettier`
- Total development time: 7 hours (spread over a couple of days, a few hours per day).