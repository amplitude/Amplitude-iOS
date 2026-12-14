### Contributing to the legacy SDK

Fork the repository and open a pull request against `main`. Follow the
[development instructions](README.md#developing) and run the `Amplitude_iOS`
tests in Xcode. Include your test results in the pull request.

Merging a pull request does not publish a release or update the hosted documentation.

### PR Commit Title Conventions

PR titles should follow [conventional commit standards](https://www.conventionalcommits.org/en/v1.0.0/).
Describe any breaking changes in the pull request body.

#### Commit Types

- `feat(<optional scope>)`: New features
- `fix(<optional scope>)`: Bug fixes
- `perf(<optional scope>)`: Performance improvement
- `docs(<optional scope>)`: Documentation updates
- `test(<optional scope>)`: Test updates
- `refactor(<optional scope>)`: Code change that neither fixes a bug nor adds a feature
- `style(<optional scope>)`: Code style changes (e.g. formatting, commas, semi-colons)
- `build(<optional scope>)`: Changes that affect the build system or external dependencies (e.g. Yarn, Npm)
- `ci(<optional scope>)`: Changes to our CI configuration files and scripts
- `chore(<optional scope>)`: Other changes that don't modify src or test files
- `revert(<optional scope>)`: Revert commit
