# Sales Assistant Vue Frontend

A Vue 3 + Vite frontend built to consume the Sales Assistant REST API.

## Features
- Configurable API base URL
- Unified search for customers, items, contacts, accounts, and phones
- Click-to-load detail view
- Pricing lookup form
- Cross-sell recommendation form
- Clean dashboard-style layout

## API Endpoints Used
- `GET /health`
- `GET /api/customers`
- `GET /api/customers/:customerId/summary`
- `GET /api/items`
- `GET /api/items/:itemId/summary`
- `GET /api/contacts`
- `GET /api/contacts/:contactId`
- `GET /api/accounts`
- `GET /api/accounts/:accountId`
- `GET /api/phones`
- `GET /api/pricing`
- `GET /api/cross-sell`

## Run locally
```bash
npm install
npm run dev
```

Default frontend URL:
```bash
http://localhost:5173
```

## Pointing to your backend
Inside the app, set the API base URL to your backend, for example:
```bash
http://localhost:3000
```

## Build
```bash
npm run build
```


## Quotation builder

This build includes a quotation creation screen that uses the workbook's **third sheet** (`Item Rate Summary`). Users can:
- search the quote catalog
- add quote lines
- choose pricing strategy per line (`minimum`, `average`, `most_common`, `most_recent`, `maximum`, or `manual`)
- generate a quotation preview from the backend
