# Contributing to MetaTag Studio

The project is in its early stages. Documentation improvements and examples of real metadata workflows are welcome. For a larger change, open a [feature request](https://github.com/SC1985/metatag-studio/issues/new/choose) before starting work.

## Reporting a problem

Include the platform, version, smallest sequence that reproduces the issue, and expected and observed results. For metadata problems, identify the input format, affected field and export mode. Use invented values and a sample you have permission to share.

Public issues and pull requests are visible to everyone. Keep client files, location data, personal details, credentials and raw diagnostic logs out of them. Report vulnerabilities through the [security policy](SECURITY.md).

## Preparing a pull request

1. Start a focused branch from the current main branch. Keep unrelated cleanup separate.
2. Preserve original files and respect the user's selected processing destination. Document any change to stored data or network requests.
3. Explain how you checked the change. For a bug fix, include a regression test where practical. For an export change, compare original file hashes and read back the output independently.
4. Document any dependency, its purpose and its license. Include required notices.
5. Use a concise pull request title that describes the change. Keep private working notes and unrelated attribution out of the public history. Preserve required copyright notices and accurate authorship.

Build and test commands will be documented when the implementation is available. For documentation changes, check links and preview the rendered Markdown. State which checks you could not run.

Contributions to the original project code are made under the [MIT License](LICENSE).
