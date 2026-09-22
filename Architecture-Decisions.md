# Architecture Decisions

This page documents key architectural choices made in the drug-info project.

## Testing Architecture

### Test Isolation: Mocha vs Jest
- Cypress uses Mocha, which has type conflicts with Jest
- Solution: Maintain two separate `tsconfig` files to keep testing contexts isolated
- Rationale: Prevents type conflicts while allowing both test frameworks

### Build Tools: Parcel vs Webpack
- Project uses Parcel for the main application
- Cypress uses Webpack internally
- Decision: Keep Cypress code separate to minimize integration complexity
- Exception: `testUtilities/mockUrl/*` can be shared since it relies only on internal types

### Cypress Environment: Docker
- Cypress runs on Docker to prevent requiring root access for test execution
- Wrapper: `cypress-docker-run.sh` script manages Docker integration
- Rationale: Improves CI/CD compatibility and local development experience
- Configuration: CYPRESS_ environment variables passed through script and env file

### Testing Strategy: Multi-Level Approach
1. **Unit Tests**: Jest with testing-library for component testing
2. **Integration Tests**: Jest with PACT for API contract verification
3. **End-to-End Tests**: Cypress against mocked or production endpoints
4. **Contract Testing**: PACT validates API compliance

### API Interaction
- Primary API: RxNav (https://rxnav.nlm.nih.gov)
- Default: Tests mock the server
- Production verification: Set `CYPRESS_USE_PROD_URL=true` to run against prod
- PACT: Generates contract files for cross-service validation

## Future Architectural Improvements
- Mock server for when API is unavailable (using PACT)
- Mock server for difficult-to-setup scenarios (advanced PACT usage)
- API compliance verification tests across services
- Build and deployment pipeline (currently untested)

## Development Environment
- Dev mode: `npm start` with Parcel hot reloading
- Browser: Cypress tests run on Chrome for performance
- Debugging: Cypress video capture enabled by default

## Board-Driven Development
- Trello board: https://trello.com/b/BIPpI0z9/drug-info
- Workflow includes: feature discovery, design, dev, testing, and deployment planning
