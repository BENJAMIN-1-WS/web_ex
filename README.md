<div align="center">

# Shopping Cart · React Exercise

![React](https://img.shields.io/badge/React-086989?style=flat-square) ![webpack](https://img.shields.io/badge/webpack-343F50?style=flat-square) ![JavaScript](https://img.shields.io/badge/JavaScript-485767?style=flat-square)

**Follow a product from a local JavaScript fixture to a cart line, a calculated total and an inventory update.**

[Exercise data](src/store/fakeProductsService.js) · [State](src/App.jsx) · [Cart item](src/components/cart-item.jsx) · [Cart total](src/pages/cart.jsx)

</div>

## What to study

This exercise uses 12 sample products. The same product ID connects the catalog, detail view and cart. All changes last for the current page session.

| Step | File | Question to answer |
| --- | --- | --- |
| 1 | [Product row](src/components/product-row.jsx) | Where does the selected quantity come from? |
| 2 | [App state](src/App.jsx) | How do the ID, count and price reach the cart? |
| 3 | [Cart page](src/pages/cart.jsx) | How are multiple line totals combined? |
| 4 | [Catalog](src/pages/products.jsx) | What changes after completing an order? |

## Run the exercise

Use Node.js and npm in the directory containing [package.json](package.json).

```sh
npm install
npx --no-install webpack serve
```

The original `npm start` command calls a missing lint script and expects a separate server folder. The command above starts the included front end directly.

Visit [the local app](http://localhost:9000/). The development server and route fallback are configured in [webpack.config.js](webpack.config.js).

## Check the calculation

Start with an empty cart and add **one Computer HP** at $15 and **two Razer Mamba Elite** units at $3 each. The expected total is **$21.00**. Remove the mouse line and check that the total returns to **$15.00**.

The separate [React Online Shop](https://github.com/BENJAMIN-1-WS/react_online_shop) repository contains a later variation of the catalog.
