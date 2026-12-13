# MboaChop Web — Lab 2

## Introduction

In this second lab, I continued working on my MboaChop Web project from Lab 1.

The main objective was to understand how TypeScript can help make a web application more reliable by using types, interfaces and data validation.

## What I Worked On

I added a typed data model for the application. This includes information about products, the catalogue and customer orders.

I also worked on:

- Creating TypeScript types and interfaces.
- Checking data using Zod schemas.
- Handling data that may be missing or invalid.
- Creating a generic function called `fetchJson<T>` to retrieve JSON data.
- Managing order statuses using TypeScript union types.
- Implementing basket operations and limits.
- Calculating basket totals using whole FCFA amounts.

I used Vitest to test the different functions and check that the application behaves correctly.

## Technologies Used

- TypeScript
- JavaScript
- Node.js
- npm
- Vite
- Vitest
- Zod

## Project Structure

- `public/data/`: Contains the menu, products, orders and vendors data.
- `src/model/`: Contains the catalogue, order types, validation schemas and status definitions.
- `src/basket/`: Contains basket operations and total calculations.
- `src/lib/`: Contains utility functions, data loading and JSON fetching.
- `src/lab/`: Contains the experiments and recap for this unit.
- `src/checkpoints/unit1/`: Contains the tests from Lab 1.
- `src/checkpoints/unit2/`: Contains the tests for Lab 2.
- `scripts/`: Contains the server-rendering and seed-checking scripts.
- `steps/`: Contains the different versions of files used during the lab.
- `exercises/`: Contains the practical exercise solutions.
- `pitfalls/`: Contains examples of common mistakes.

## How to Run the Project

To install the dependencies:

    npm ci

To run the tests:

    npm test

To check the TypeScript code:

    npm run typecheck

To validate the project data:

    npm run seed

To start the development server:

    npm run dev

To build the project:

    npm run build

## Conclusion

In this lab, I learned how to use TypeScript to organise and protect application data. I also learned how to validate information before using it and how to manage a shopping basket with proper types and calculations.

This lab helped me understand why TypeScript is useful when developing larger web applications.
