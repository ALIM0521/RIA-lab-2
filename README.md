
# Lab 2 — TypeScript for the Browser

## 1. Introduction

In this lab, I continued working on the MboaChop Web application, focusing on TypeScript and data management.

I used TypeScript to define application models, validate data, manage asynchronous operations, and implement basket calculations. I also worked with runtime validation to ensure that the application handles data correctly.

## 2. Objectives

The main objectives of this lab were to:

- Define TypeScript types and interfaces for application data.
- Understand optional and nullable properties.
- Use unknown types and type guards.
- Validate JSON data using Zod.
- Implement a generic `fetchJson<T>` function.
- Handle asynchronous requests and errors.
- Create and manage order status types.
- Implement basket operations.
- Calculate basket totals and delivery fees.
- Work with integer FCFA values.
- Test the application using Vitest.
- Improve type safety and data reliability.

## 3. Technologies and Tools

- HTML5
- CSS3
- JavaScript
- TypeScript
- Node.js
- npm
- Vite
- Zod
- Vitest

## 4. Project Structure

- `public/data/`: Contains application data in JSON format.
- `src/model/`: Contains TypeScript models, interfaces, schemas, and type guards.
- `src/basket/`: Contains basket operations and calculation functions.
- `src/lib/`: Contains shared utilities and data-loading functions.
- `src/lab/`: Contains practical experiments.
- `src/checkpoints/`: Contains tests from the different units.
- `scripts/`: Contains scripts for validating application data.

## 5. Installation and Execution

To install dependencies:

```bash
npm install
```

To run the tests:

```bash
npm test
```

To check TypeScript:

```bash
npm run typecheck
```

To validate the supplied data:

```bash
npm run seed
```

To start the development server:

```bash
npm run dev
```

To generate the production build:

```bash
npm run build
```

## 6. Conclusion

This lab improved my understanding of TypeScript and its importance in browser application development. I learned how to define reliable data structures, validate external data, handle asynchronous operations, and perform accurate basket calculations.
