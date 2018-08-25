### What does it do?
It executes a specified list of instructions on each commit and PR.
### When to use?
Once the CI requirements go beyond a simple build and test run (e.g., for complex builds, deployment, etc.).
### How to use?
1. [Add Project](https://circleci.com/add-projects/gh/gofunky)
1. Add `.circleci/config.yml` according to your language (e.g., using orbs)
1. Add Badge
### Badge code
```Markdown
[![CircleCI](https://circleci.com/gh/gofunky/guidelines/tree/master.svg?style=shield)](https://circleci.com/gh/gofunky/guidelines/tree/master)
```
