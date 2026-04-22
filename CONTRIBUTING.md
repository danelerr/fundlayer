# Contributing to FundLayer

Thank you for your interest in contributing to FundLayer: Open RFP Hub.

## How to contribute

### Report issues
- Use GitHub Issues for bugs, feature requests, or data quality concerns.
- For schema change proposals, open a discussion first.

### Submit code
1. Fork the repository.
2. Create a feature branch from `main`.
3. Make your changes with clear commit messages.
4. Ensure schema validation passes: `npx ajv validate -s packages/schema/rfp-object.schema.json -d your-example.json`
5. Open a pull request with a clear description.

### Submit a funding opportunity
- Use the submission API endpoint (`POST /submissions`) or the frontend form.
- Community submissions are reviewed before publication. See [governance](docs/governance.md).

### Become a verified publisher
- See [publisher onboarding](docs/publisher-onboarding.md) for the verification process.

## Schema changes
- Changes to the RFP object schema follow a public RFC process.
- Open a GitHub Discussion with the `schema-rfc` label.
- Minor changes (new optional fields) can be merged with maintainer approval.
- Breaking changes require community discussion and a major version bump.

## Code of conduct
- Be respectful and constructive.
- Focus on the shared goal of open ecosystem infrastructure.
- Follow the project's non-discrimination policies documented in [governance](docs/governance.md).

## License
By contributing, you agree that your contributions will be licensed under MIT.
