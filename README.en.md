# Kabom: video game store

[Português](README.md) · **English**

An online video game store made for the A3 assessment of the Software Engineering Models, Methods and Techniques course (2024) and rebuilt in 2026 in the style of big tech stores: storefront, cart and checkout, plus an admin area. It runs straight in the browser, with no server or installation. It is a study project: nothing is charged. The site itself is in Portuguese.

![Store front](docs/imagens/loja.png)

## What it does

**Store (`index.html`)**

- Storefront with 16 consoles, search (ignores accents and case), category filter (PlayStation, Xbox, Nintendo) and sorting by price, name or biggest discount.
- Deals: products with an old price show a discount tag and appear in the **Ofertas** (deals) filter.
- Favorites (heart on the card), saved in the browser, with a shortcut at the top.
- Product details page (click the card): price, installment table and quantity.
- Each product shows the PIX price (10% off) and up to 10 interest-free installments.
- Side cart: increase, decrease and remove items, with subtotal and PIX total.
- Checkout: customer data, payment method (PIX, bank slip, credit card with installments or debit) and a confirmation with the order number.
- Phone and CPF masks; the CPF is checked by its check digits.
- Customers who buy again with the same e-mail get their record updated, without duplicates, and their data is filled in automatically.
- **Meus pedidos** (my orders): look up orders and their status by e-mail.

**Admin area (`admin.html`)**

- One section at a time, in tabs: **Resumo** (summary), **Clientes** (customers), **Produtos** (products) and **Pedidos** (orders).
- Summary: amounts received and pending, counts and the latest orders, with a **Restaurar dados de exemplo** (restore sample data) button.
- Customers and products: list search and a collapsed form (opens with "New..." or "Edit"). A product accepts an old price (it becomes a deal).
- Orders: search, status filter, manual orders and status changes (Pending, Paid, Canceled). Orders placed in the store show up here.

Both pages share the same data, saved in the browser (`localStorage`). An order keeps a copy of the name and price, so editing or removing a product does not change past orders.

## How to use

Open `index.html` in the browser (the store). The **Admin** link at the top goes to the admin area. No server needed.

The site also runs on GitHub Pages, since it is just static files. There, and when opening the file locally, the data (orders, customers, favorites and cart) stays only in each person's browser: visitors don't see anyone else's orders, and the admin only shows what was done in that browser.

## Structure

```text
index.html             # store: storefront, details, cart, checkout and my orders
admin.html             # admin area: summary, customers, products and orders
css/loja.css           # store look (mobile first)
css/admin.css          # admin additions (uses the store base)
js/dados-exemplo.js    # initial data
js/util.js             # formatting, masks (CPF, phone), CPF validation and creating elements without innerHTML
js/dados.js            # shared data: localStorage, ids, prices and orders
js/loja.js             # storefront, favorites, details, cart, checkout and order lookup
js/admin.js            # admin records and orders
img/logo.png           # the Kabom ninja
img/produtos/          # console photos (credits in img/produtos/CREDITOS.md)
CLAUDE.md, AGENTS.md   # guidance for whoever works on the project (kept identical)
LICENSE                # MIT license
```

## Tech stack

Plain HTML, CSS and JavaScript, no libraries.

## Credits

Most product photos come from Wikimedia Commons, in the public domain or CC BY-SA; authors and licenses in [`img/produtos/CREDITOS.md`](img/produtos/CREDITOS.md). The Kabom name, logo and look belong to the project. Console brands belong to their owners.

## License

Code under [MIT](LICENSE). Photos follow the licenses listed in the credits.
