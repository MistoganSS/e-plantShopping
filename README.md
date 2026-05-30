# 🌱 E-PlantShopping

An online plant store interface developed with React and Vite. The application allows users to browse indoor plants by category, add products to a shopping cart, manage quantities, and review order totals through a clean and responsive user experience.

## Preview

Live Application: 

https://mistoganss.github.io/e-plantShopping/
---

## Overview

E-PlantShopping simulates the front-end of a plant e-commerce platform. Users can explore a curated collection of houseplants, organize purchases through a centralized cart powered by Redux Toolkit, and navigate seamlessly between the product catalog and cart pages.

The project focuses on state management, reusable React components, responsive layouts, and modern frontend development practices.

---

## Built With

- React 19
- Vite
- Redux Toolkit
- React Redux
- GitHub Pages

---

## Main Functionality

### Plant Discovery

- Browse a collection of indoor plants.
- Products are organized into multiple categories for easier navigation.
- Each item includes:
  - Product image
  - Plant name
  - Price information
  - Add-to-cart action

### Shopping Cart Management

- Add products directly from the catalog.
- Prevent duplicate additions by disabling products already in the cart.
- Increase or decrease item quantities.
- Remove products from the cart at any time.
- Automatically update the cart indicator in the navigation bar.

### Cart Summary

- Display all selected products.
- Show quantity and pricing details for each item.
- Calculate item subtotals dynamically.
- Generate the overall purchase total.
- Provide quick access to continue browsing products.


---

## Project Structure

```text
src/
└── assets/

public/
package.json
vite.config.js
```

---

## Running the Project Locally

### Clone the repository

```bash
git clone https://github.com/MistoganSS/e-plantShopping.git
```

### Navigate into the project

```bash
cd e-plantShopping
```

### Install dependencies

```bash
npm install
```

### Start the development server

```bash
npm run dev
```

The application will be available at:

```text
http://localhost:5173
```

---

## Learning Objectives

This project demonstrates:

- State management with Redux Toolkit
- Component-based architecture in React
- Client-side navigation
- Responsive UI development
- E-commerce cart workflows
- Modern tooling with Vite

---

## Deployment

The application is deployed using GitHub Pages and can be accessed through the live URL above.