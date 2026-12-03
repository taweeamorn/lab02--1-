# 953261 Lab 2 — Kad Café (Modern JavaScript)

| | |
|---|---|
| **Name** | Taweeamorn|
| **Nickname** | Beef |
| **Student ID** | 692115016 |
| **Section** | 701 |


## How to run

```bash
cd lab02
npm run warmup   # Part B
npm test         # Part C
npm start        # Part D — the daily report
```

## My own function (Part D)

export function cheapestItem(menu) {
  return menu.reduce((cheapest, item) =>
    item.price < cheapest.price ? item : cheapest
  );
} This function filters the menu to find items cheapest

## What I learned today

Learned how to use built-in JavaScript Array methods 
how to use const
## AI-use statement

I use chat gpt to explain some code , how to use array logic and how to write my own function
