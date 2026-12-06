# 953261 Lab 3 — Kad Café Online Menu (fetch + DOM)

| | |
|---|---|
| **Name** | Thanakorn Charnpatanakorn |
| **Nickname** | Ken Ken |
| **Student ID** | 692115019 |
| **Section** | 701 |

## How to run

```bash
cd lab03
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # Part D — open http://localhost:3000   (stop with Ctrl + C)
npm run slow     # the API waits 2 s → you should see "Loading menu…"
npm run broken   # the API returns 500 → you should see your error message
```

## Screenshot

![My Kad Café page](screenshot.png)

## What I learned today

`fetch` needs `await` twice: once to wait for the server's response, and once for `res.json()` to read the body and turn it into data. While waiting, my page shows "Loading menu…", and if the request fails it shows a red error message.

## AI-use statement

I used Claude to help me understand the concepts in this lab (async/await, fetch, Promise.all and the DOM) and to help me with the code. I read through the code and can explain each part.