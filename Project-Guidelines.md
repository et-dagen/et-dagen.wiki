# Guidelines



## Development



### Issues

Issues should be created for all new features and bugs. The issue should be assigned to the person who will be working on it. The issue should be labeled with the appropriate label(s).

When deciding to work on a new issue, assign yourself to the issue and move it to the `In progress` column on the project board.

When opening a branch for the issue, click the `Create a branch` under `Development` on the GitHub issue page. Name the branch `feature/issue_number-issue-title-in-kebab-case`, and select `Checkout locally`. For example, if the issue number is 42 and the issue title is `Add a new page`, the branch should be named `feature/42-add-a-new-page`.

When the issue is completed, create a pull request and assign the pull request to the person who should review it. The issue should be moved to the `In review` column on the project board.

When the pull request is approved, merge it into the `main` branch and close the issue.




### Branches

_NB! All branches created working on issues should be branched off of `dev`._

The project uses the following branch naming conventions:

- `main` - The main branch. This branch is protected and requires a pull request to be merged.
- `feature/issue_number-issue-title-in-kebab-case` - A branch for a new feature.
- `fix/...` - A branch for a bug fix.
- `refactor/...` - A branch for refactoring.
- `chore/...` - A branch for miscellaneous tasks.
- _More may be added in the future._




### Commits

- See [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0-beta.4/#summary) conventions for commit messages.

- The projects has been configured with a [husky pre-commit](https://github.com/typicode/husky) hook that runs `npm run lintfix` before every commit. This ensures that the code style is consistent.




### Pull requests

- Pull requests should be created for all new features and bugs. The pull request should be assigned to the person who should review it. The pull request should be labeled with the appropriate label(s).



## Wiki Documentation
To maintain consistency and ease of understanding, we follow the following documentation standards:

1. Use Markdown: Write documentation using Markdown syntax for easy readability and portability.
2. Use headings: Structure your documentation using headings and subheadings.
3. Provide examples: Include code snippets and examples to demonstrate the usage of different features.
4. Add diagrams and images: Use visual aids to clarify complex concepts or workflows.
5. Update regularly: Keep the documentation up to date as the project evolves.