# Project Overview

## About drug-info

drug-info is a web application project that provides drug information using external APIs. The project emphasizes test-driven development, end-to-end testing, and modern development practices.

## Development Workflow

The project follows these key processes:

1. **Update the board** - Track work on [Trello](https://trello.com/b/BIPpI0z9/drug-info)
2. **Prototype changes and features** - Experiment in the `prototypes/` directory
3. **Add Cypress end-to-end tests** - Ensure application functionality
4. **Test drive work using Jest** - Unit and integration testing
5. **Run the app in dev mode** - Local development server
6. **Lint** - Code quality and consistency
7. **Build and distribute** - Production builds (not fully supported yet)
8. **Periodically run tests against the API** - Verify compliance

## Key Technologies

### Testing
- **Cypress**: End-to-end testing with Docker support
  - Runs against Chrome for optimal performance
  - Uses testing-library for selectors
  - Can mock the server or run against production
  - Captures videos by default for debugging
- **Jest**: Unit and integration testing
  - Uses testing-library for component testing
  - Implements PACT for API mocking
- **PACT**: API contract testing and mocking
  - Generates pact.json files for contract verification
  - Can be used to stand up mock servers

### Build & Development
- **Parcel**: Main build tool
- **Webpack**: Used for Cypress configuration
- **TypeScript**: Two separate tsconfig files for Jest and Cypress contexts
- **ESLint**: Code linting with automated checks in VS Code

## Development Commands

| Command | Purpose |
|---------|---------|
| `npm install` | Install dependencies (may require sudo for Cypress) |
| `npm start` | Run app in development mode |
| `npm test` | Run Jest tests |
| `npm test -- --watch` | Run Jest in watch mode |
| `npm run cy:run` | Run Cypress tests (requires Docker) |
| `CYPRESS_USE_PROD_URL=true npm run cy:run` | Run Cypress against production API |
| `npm lint` | Run ESLint |
| `npm build` | Build for production |

## Project Structure

### Prototyping
- Add directories under `prototypes/` with `index.js` and `index.html`
- Reference or copy code from `src/` directory
- Keep for reference or delete when done
- Example: `prototypes/story1`

### Shared Test Utilities
- `testUtilities/mockUrl/*` - Shared between Cypress and Jest tests
- Contains only types defined in the codebase

## Cypress with Docker

Cypress runs in Docker to avoid requiring root access:
- Wrapped in `cypress-docker-run.sh` shell script
- Uses additional scripts and env files to pass `CYPRESS_*` environment variables
- See script comments for adding new variables

## API Integration

The application integrates with the RxNav API (https://rxnav.nlm.nih.gov) for drug information:
- Tests can run against mocked servers or production
- PACT files document expected API behavior
- Future plans include automated API compliance testing

## Deployment Status

The build and deployment process is mostly untested as the application has not been deployed to production yet.
