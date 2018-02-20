## Git and GitHub Process

We will host the site from the `master` branch. All pull requests will be merged into the `development` branch and once it's determined that the changes are successful, with no additional bugs, the project manager will merge from the `development` branch to the `master` branch for publication.

Each person's work will be done in their own fork and in a separate branch.

## Specific Contribution/Merge Process

1. We only merge into the `development` branch. When all of us agree that `development` is stable and bug-free, we'll merge it into the `master` branch.

2. All changes will be done in a feature branch in the contributor's private fork of the project.

3. The contributor will then create a pull request from the private fork into the `development` branch of the main repo.

4. The contributor will fix any merge conflicts that may come up while the pull request is waiting to be approved.

5. At least two team members must review and accept the code in order for the pull request to be accepted.

6. Once the pull request is accepted, it will be merged into the `development` branch when the pull request:

    + meets the requirements above
    + satisfies the coding standards
    + shows that all merge conflicts have been resolved
    + has been reviewed and approved by at least two team members

7. A pull request cannot be accepted and/or reviewed by the same person that created the pull request. So, for example, @adeen-s's pull requests must follow this process, be reviewed by two other team members, and be accepted by @praveeno when the pull request is ready.