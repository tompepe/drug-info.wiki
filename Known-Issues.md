# Known Issues

This page tracks known issues and limitations in the drug-info project.

## Build and Deployment

### Build and Deployment Pipeline
- **Status**: Mostly untested
- **Issue**: The app has never been deployed to production
- **Impact**: Build process (`npm build`) and deployment procedures are unverified
- **Action**: Full end-to-end deployment should be tested before going live

## Setup and Installation

### Scripts and Dependencies
- **Issue**: Some scripts in `scriptsUsedForSetup.sh` were required for the original setup
- **Status**: Hopefully not required for new dev boxes
- **Expected**: `npm install` should be sufficient
- **Note**: Cypress may require `sudo npm install` due to its system dependencies
- **Action**: Consider documenting any unexpected setup issues encountered

## Development Environment

### Cypress Local Debugging
- **Issue**: Interactive mode currently requires Cypress to be installed locally
- **Impact**: Running Cypress in debug/interactive mode is less convenient in containerized setups
- **Workaround**: Use video recordings (enabled by default) for post-test debugging

### Type Configuration Complexity
- **Issue**: Maintaining two separate `tsconfig` files to separate Jest and Cypress contexts
- **Impact**: Additional complexity in TypeScript configuration
- **Mitigation**: Strict separation of test code and shared utilities

## Future Considerations

### Advanced Testing Infrastructure
- Mock server for API unavailability not yet implemented
- Mock server for complex scenario testing not yet implemented
- API compliance verification tests need to be established
- Consider periodic automated verification runs against the API

### Documentation
- `scriptsUsedForSetup.sh` may need updating as project evolves
- Deployment procedures need to be documented and tested
- CI/CD pipeline should be formally defined

## Reporting Issues
For new issues discovered during development:
1. Check this page first
2. Update the [Trello board](https://trello.com/b/BIPpI0z9/drug-info)
3. Document workarounds if available
4. Create an issue in the repository if needed
