### What does it do?
By default, it builds a Dockerfile. Different instructions can be defined in a config file.
### When to use?
If builds have to be fast and simple and don't need additional arguments or secrets.
### How to use?
1. Check that the Dockerfiles contain default ARGs that successfully pass a `docker build .` build
2. Go to [settings](https://github.com/organizations/gofunky/settings/installations/281911) and enable the chosen repository