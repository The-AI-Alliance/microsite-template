# [PR Template] Website or Other Documentation Changes

> Replace the title with a more descriptive alternative. Delete
> content below that doesn't apply to your PR. Also delete this note!

## Description of Changes

Provide a brief description of the documentation or website changes:

* What content was added/modified/removed?
* Why were these changes made?
* How do these changes improve the documentation/website?

## Related Issues

List any related issues or PRs that this submission addresses:

* Issues: (e.g., #123, #456)
* PRs: (e.g., #789)

## Preview

Provide a link to a preview of the changes (if applicable) or just say that running `make view-local` is sufficient to see them. What should the reviewer check out, specifically?

## Checklist

Confirm that the following have been completed, where applicable:

- [ ] I have read and understood the [CONTRIBUTING](https://github.com/The-AI-Alliance/community/blob/main/CONTRIBUTING.md) guide.

For general documentation changes:

- [ ] I have followed the documentation style guide.
- [ ] I have included appropriate screenshots, example code, etc., where applicable.

For changes to the GitHub Pages website in the `docs/` directory:

- [ ] I have verified the website builds successfully, i.e., `make view-local` runs without errors.
- [ ] I have checked that external links have `target="..."` specifications by running `tools/check-external-links.sh` and fixed any missing cases. (This tool doesn't add missing links nor does it verify the links are valid.)

For code changes:

- [ ] I have tested the code changes in my local development environment.
- [ ] I have added and/or updated tests for all code changes.
- [ ] I have followed the existing code styles and conventions.
- [ ] I have removed all API keys and other sensitive information.
- [ ] I have updated any related documentation.
- [ ] I have confirmed that the command `make before-pr` completes successfully.
