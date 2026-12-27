# Sasta Bazar

An online shop for clocks, watches, home and desk things, and gifts. Customers choose products, and the order is sent on WhatsApp.

**Live site:** https://sasta-bazar-sage.vercel.app

## What it does
- Search, categories, sorting, saved products and a cart
- A product page for every item, with its own link
- Checkout that writes the whole order as a WhatsApp message
- An animated shopping bag that follows the page and catches each product
- An admin page to add, edit, hide and delete products

## Made with
- HTML, CSS and JavaScript, with no framework and no build step
- Firebase Authentication for the admin login, and Cloud Firestore for products and photos
- Matter.js for the falling products, and WebGL for the dot portrait

## Folders
| Path | What is inside |
|---|---|
| `index.html` | The shop |
| `admin/` | The admin page |
| `img/` | Pictures |
| `js/`, `fonts/` | Movement library and fonts |

## Run it on your computer
```
python -m http.server 8000
```
Then open http://localhost:8000

## About the Firebase key
The Firebase web key in the code is public by design. The database is protected by its rules: anyone can read the products, and only the owner's account can change them.

## Author
Saqib Hassan Khan
