# React Admin Dashboard

A front-end admin dashboard built with React and TypeScript. It shows summary cards, charts, and data tables for users and products.

> Learning project: built to practise React component structure, charts, and data grids. All data is static sample data.

## Features

- Dashboard home page with summary cards and bar, area, and pie charts
- Users and products tables with sorting, filtering, and pagination
- Detail pages for a single user and a single product
- "Add new" form dialog generated from the table columns
- Responsive layout written in Sass

## Tech stack

React 18, TypeScript, Vite, React Router, MUI X Data Grid, Recharts, Sass

## Run locally

Requires Node.js 18 or newer.

```bash
git clone https://github.com/AbdElRahman-7/react_dashboard.git
cd react_dashboard
npm install
npm run dev
```

Vite prints the local address in the terminal. Use `npm run build` to create a production build.

## Project structure

```text
src/
  components/   Reusable UI: charts, data table, menu, navbar, dialogs
  pages/        Home, users, user, products, product, login
  styles/       Global styles, variables, and responsive mixins
  data.ts       Sample data for the charts and tables
```

## Current limitations

- There is no backend. Adding and deleting rows does not save anything.
- The login page is a placeholder.
