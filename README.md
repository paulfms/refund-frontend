# Refund

**English** · [Português](./README.pt-BR.md) · [Live demo](https://paulfms.github.io/projeto-refund-frontend/)

## About

Build an expense report in the browser. Add a description, choose a category, enter an amount, then remove an entry to see the item count and total change.

## Screenshots across devices

![Refund · Desktop](./docs/screenshots/desktop.jpg)

| Tablet | Mobile |
| --- | --- |
| ![Refund · Tablet](./docs/screenshots/tablet.jpg) | ![Refund · Mobile](./docs/screenshots/mobile.jpg) |

## Technologies and structure

| Location | Responsibility |
| --- | --- |
| [`scripts.js`](./scripts.js) | Formats values in BRL and derives the total from the expense list whenever an item changes. Refreshing starts a new list. |
| [`img`](./img) | Category icons distinguish expense types in the report. |

[Original project notes and acknowledgments](https://github.com/paulfms/projeto-refund-frontend/blob/99b6ce641cce84dd37e2101b4489965691a7863f/README.md)

## How to test locally

From the repository root, serve the files with Python 3 and open <http://localhost:8000>.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Add two expenses of R$ 10 and R$ 20. Remove the first entry and check that one item and R$ 20 remain.
