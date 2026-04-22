# InterviewManagement

This project was generated with [Angular CLI](https://github.com/angular/angular-cli) version 17.1.3.

## Backend API (local)

The ASP.NET API is under `API.internship/API`. It expects SQL Server (for example in Docker on port 1433) and a working connection string.

- In `API.internship/API/appsettings.json`, replace `__REPLACE__` in `ConnectionStrings:DefaultConnection` with your real SQL password for local development, or set the environment variable `ConnectionStrings__DefaultConnection` to a full connection string. **Do not commit real passwords to a public repository.**
- From `API.internship/API` (with .NET 8 SDK installed): `dotnet run --launch-profile http`. The HTTP URL is defined in `Properties/launchSettings.json` (commonly `http://localhost:5266`).

## Frontend (local)

The Angular app is under `UI`. Set the API base URL in `UI/src/url-configs/url-configs.ts` to match your running API (for example `http://localhost:5266/api/`). From `UI` run `npm install` and `npm start` (or `ng serve`).

## Development server

Run `ng serve` for a dev server. Navigate to `http://localhost:4200/`. The application will automatically reload if you change any of the source files.

## Code scaffolding

Run `ng generate component component-name` to generate a new component. You can also use `ng generate directive|pipe|service|class|guard|interface|enum|module`.

## Build

Run `ng build` to build the project. The build artifacts will be stored in the `dist/` directory.

## Running unit tests

Run `ng test` to execute the unit tests via [Karma](https://karma-runner.github.io).

## Running end-to-end tests

Run `ng e2e` to execute the end-to-end tests via a platform of your choice. To use this command, you need to first add a package that implements end-to-end testing capabilities.

## Further help

To get more help on the Angular CLI use `ng help` or go check out the [Angular CLI Overview and Command Reference](https://angular.io/cli) page.
