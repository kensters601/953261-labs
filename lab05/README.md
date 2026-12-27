# 953261 Lab 5 — Kad Café Website (EJS)

| | |
|---|---|
| **Name** | Thanakorn Charnpatanakorn |
| **Nickname** | Ken Ken |
| **Student ID** | 692115019 |
| **Section** | 701 |

## How to run

```bash
cd lab05
npm install      # once, after git clone: downloads Express and EJS into node_modules
npm test         # Tasks 1–6
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My pages

| Address | Template | Data it gets |
|---|---|---|
| `/` | `home.ejs` | `title`, `shop` |
| `/menu` | `menu.ejs` | `title`, `items` (all, or only `?category=`) |
| `/menu/:id` | `item.ejs` | `title`, `item`; unknown id: 404 page |
| `/about` | `about.ejs` | `title`, `shop` |
| any other address | `404.ejs` | `title`; status 404 |

## Screenshot

![My Kad Café menu page](screenshot.png)

## What I learned today

`<% %>` runs JavaScript, such as a loop or an if, and shows nothing. `<%= %>` shows a value and makes it safe by turning characters like `<` into text, so it is used for all data. `<%- %>` shows raw HTML and is only used for `include`. We use partials so the head, header and footer are written once and used on every page; a new link such as About is then added in one file instead of every page.

## AI-use statement

I used Claude to help me with the code for this lab. I read through the code and can explain each part.