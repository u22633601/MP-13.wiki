# •	Stable Branch
The stable branch is a long-lived branch in the Git repository that contains the latest stable and production-ready version of the software. Once developement is completed and all tests from unit test to end to end tests have been completed and passed, all the code from the working branch will be pushed to the stable branch, to indicate that the project has been completed successfully.
# •	Working Branch
The working branch is a temporary branch created by developers to work on specific features, bug fixes, or enhancements. Code and features will only be pushed to this branch when deemed completed and bug free. This branch should only have features that has passed all it's unit tests as this branch is going to be pulled from consistently by other developers who'll need up to date with the working branch before pushing the features they were working on.
# •	Workflows
Workflows are automated processes or pipelines set up using GitHub Actions or similar CI/CD tools to streamline software development and deployment. Workflows automate tasks such as building, testing, deploying, and releasing software.
## o	Auto Deploy
Auto deploy workflow automatically deploys the application to a staging or production environment whenever changes are pushed to specific branches, such as the stable branch or feature branches that have passed tests.
## o	Auto Merge
Auto merge workflow automatically merges approved pull requests into designated branches, such as the stable branch, once all required checks and tests have passed.
## o	Auto Release
Auto release workflow automatically creates and publishes new releases of the software based on specific triggers, such as the completion of a successful deployment or the merging of changes into the stable branch.
## o    Build
Build workflow compiles the source code, runs unit tests, and generates artifacts or binaries required for deployment. It ensures that the software builds successfully and passes basic tests before further deployment or release.
## o    Codecov
Codecov workflow integrates with a code coverage tool to measure the percentage of code covered by automated tests. It provides insights into the effectiveness of test suites and helps identify areas of code that need additional 
## o    Deploy
Deploy workflow automates the deployment of the application to staging, testing, or production environments. It may involve tasks such as copying files to servers, configuring infrastructure, and starting or restarting services.
## o    Merge
Merge workflow automates the process of merging changes from feature branches into the stable branch or other designated branches. It ensures that merges are performed consistently and in accordance with defined rules or policies.
## o   Release
Release workflow automates the process of creating and publishing new releases of the software. It may involve tagging the codebase, generating release notes, updating version numbers, and publishing artifacts to distribution channels.
## o   Test
Test workflow runs automated tests, including unit tests, integration tests, and end-to-end tests, to verify the correctness and functionality of the software. It provides feedback to developers on the quality of their changes and helps prevent regressions.
# •	Branching Strategy
# •	Commits
# •	Pull Requests
# •	Issues
# •	CI/CD Strategy 
# •	Deployment
