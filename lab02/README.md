# 953261 Lab 2 — Kad Café (Modern JavaScript)

| | |
|---|---|
| **Name** | Thanakorn Charnpatanakorn |
| **Nickname** | Ken Ken |
| **Student ID** | 692115019 |
| **Section** | 701 |

## How to run

```bash
cd lab02
npm run warmup   # Part B
npm test         # Part C
npm start        # Part D — the daily report
```

## My own function (Part D)

`itemsWithTag(menu, tag)` returns the names of all menu items that have a given tag. For example, `itemsWithTag(menu, "spicy")` returns `["Khao Soi", "Basil Chicken Rice"]`.

It works in two steps. First, `filter` with `includes` keeps only the items whose `tags` array contains the tag. Then `map` takes just the name from each of those items.


## What I learned today

I learned how to work with arrays of objects using `map`, `filter`, `find` and `reduce` instead of loops. I also learned how to use spread to copy an object without changing the original, and how `export` and `import` let me split my code across files.

## AI-use statement

I used Claude to explain concepts I found confusing, including `map`, `filter`, `find`, `reduce`, spread, template literals, and `import`/`export`. It helped me understand how each one works so I could write the code myself.
