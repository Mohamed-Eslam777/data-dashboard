# Data Dashboard

A web app that reads a CSV file in the browser and shows it as charts.

Live version: https://mohamed-eslam777.github.io/data-dashboard/

## Features
- Upload a CSV file with column headers in the first row
- Choose a category column and a number column
- Bar chart of the total for every category
- Pie chart of the top 10 categories, with the rest grouped as "Other"

## Tech stack
- React (Create React App)
- Chart.js, PapaParse, Framer Motion

## How to run
You need Node.js.

```bash
npm install
npm start
```
Open http://localhost:3000.

Build for production:
```bash
npm run build
```

Publish to GitHub Pages:
```bash
npm run deploy
```
