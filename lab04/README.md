# 953261 Lab 4 — Kad Café Server (Node.js + Express 5)

| | |
|---|---|
| **Name** | Thanakorn Charnpatanakorn |
| **Nickname** | Ken Ken |
| **Student ID** | 692115019 |
| **Section** | 701 |

## How to run

```bash
cd lab04
npm install      # once, after git clone: downloads Express into node_modules
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My API

| Request | Answer |
|---|---|
| `GET /api/shop` | 200, the shop object |
| `GET /api/menu` | 200, all 9 menu items |
| `GET /api/menu?category=drink` | 200, only the items in that category |
| `GET /api/menu/:id` | 200, one menu item; 404 `{ error }` if the id is unknown |
| `POST /api/orders` | 201, the new order; 400 `{ error }` if the item is unknown or qty is not a whole number of 1 or more |
| `GET /api/orders` | 200, an array of all orders |
| `DELETE /api/orders/:id` | 204 with no body; 404 `{ error }` if the order does not exist |
| any other `/api` address | 404 `{ error: "No route METHOD /api/..." }` |

## Screenshot

![My Kad Café order page](screenshot.png)

## What I learned today

A 400 means the request itself is wrong, for example an unknown itemId or a qty of 0, so the user must fix what they sent. A 404 means the thing they asked for does not exist, for example a menu item or an order with that id. My orders are gone after a restart because they are stored only in the `orders` array in memory, and the array is empty again when the server starts; a database in Week 8 will keep them.

## AI-use statement

I used Claude to help me with the code for this lab. I read through the code and can explain each part.
