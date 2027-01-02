# Local Administration

This directory contains the local Angular application used to administer Media Manager. Its intended workflows include managing media and event information, importing media, and coordinating local and remote data operations.

The initial workspace uses Angular 22.3, Angular Material 22.3, TypeScript, CSS, and Angular routing. Angular Material is configured with its Azure/Blue starter theme. The project name is `media-manager-admin`.

## Development

Install the locked dependencies and start the development server from this directory:

```powershell
npm ci
npm start
```

The development server is available at `http://localhost:4200/`. Create a production build with `npm run build`.

Angular 22.3 supports Node.js `^22.22.3`, `^24.15.0`, or `^26.0.0`, according to the [Angular compatibility table](https://angular.dev/reference/versions). See [Top-Level Technologies](../docs/TECHNICAL-DETAILS/TOP-LEVEL-TECHNOLOGIES.md) for the project's technology decisions.
