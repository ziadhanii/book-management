# Book Management

A book management web application built with Angular 18, TypeScript, and NgRx for state management.

## Technologies Used

- **Framework:** Angular 18 (`@angular/core`, `@angular/router`, `@angular/forms`, `@angular/animations`)
- **State Management:** NgRx (`@ngrx/store`, `@ngrx/effects`)
- **Reactive Programming:** RxJS
- **Language:** TypeScript 5.5
- **Testing:** Jasmine & Karma

## Project Structure

- `src/app/` — Application modules, routing, and root component (`app.module.ts`, `app-routing.module.ts`, `app.component.*`)
- `src/main.ts` — Application entry point
- `src/styles.css` — Global styles
- `angular.json` — Angular CLI configuration
- `package.json` — Dependencies and npm scripts

## Getting Started

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the development server:
   ```bash
   npm start
   ```
   Navigate to `http://localhost:4200/`.
3. Build for production:
   ```bash
   npm run build
   ```
4. Run unit tests:
   ```bash
   npm test
   ```
