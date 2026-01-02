# Contributing

Thanks for considering contributing to Bio3SourcenextSaveEditor. This file explains the contribution flow and guidelines.

## How to contribute

1. Fork the repository.
2. Create a feature branch for your change.
3. Implement code and tests where applicable.
4. Open a pull request against `master` with a clear description of the change.

## Coding guidelines

- Keep `Library` UI-agnostic. Add UI code in the `Bio3SourcenextSaveEditor` project.
- Preserve VB coding style used in the repository.
- Add unit tests for parsing/serialization logic where practical.

## Design suggestions

- For frequent mutations consider adding helper methods to `SaveGame` (e.g., `SetInventoryItem`) to avoid copying.

## Reporting bugs

- Include steps to reproduce, environment details, sample save file where appropriate.

