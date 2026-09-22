# Coding Standards

This project follows a consistent approach to code quality and style:

## Linting
- ESLint rules are configured with recommendations from the tech stack
- Some custom resolutions are in place to prevent rule conflicts
- The only custom opinion: allow `<h1>{ value }</h1>` on the same line
- Visual Studio Code should lint automatically
- Run linting manually with `npm lint`

## Testing Frameworks
- **Unit & Integration Tests**: Jest with testing-library
- **End-to-End Tests**: Cypress with testing-library selectors
- **Contract Testing**: PACT for API contract verification

## TypeScript Configuration
- Two separate `tsconfig` files maintain boundaries between Jest and Cypress
- Cypress uses Mocha which conflicts with Jest types
- Cypress uses Webpack while the project uses Parcel
- Minimize code reuse between Cypress and other code (except for shared testUtilities that rely only on internal types)

## Testing Standards
- Jest tests run with `npm test` or `npm test -- --watch`
- Cypress tests run in Docker with `npm run cy:run`
- Use `CYPRESS_USE_PROD_URL=true npm run cy:run` to test against production
- Cypress tests use Chrome for optimal performance
- Cypress captures videos by default for debugging

## Code Organization
- Prototypes go in `/prototypes` directory with at least `index.js` and `index.html`
- Delete prototype directories when done or keep for reference
- See `prototypes/story1` for examples

## Development Workflow
1. Update the board (Trello)
2. Prototype changes and features
3. Add Cypress end-to-end tests
4. Test drive with Jest
5. Run the app in dev mode
6. Lint
7. Build and distribute (when ready)
8. Update the board
