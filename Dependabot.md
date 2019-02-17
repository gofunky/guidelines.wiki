### What does it do?
It automatically updates dependencies in Dockerfiles' `FROM` instructions and go dep dependencies.
### When to use?
If `Gopkg.toml` or `Dockerfile*` exist in the repository.
### How to use?
1. Add the [/.dependabot/config.yml](https://dependabot.com/docs/config-file/)
1. Add badge by commenting `@dependabot badge me` in the first PR

### Badge code
```Markdown
[![Dependabot Status](https://api.dependabot.com/badges/status?host=github&repo=gofunky/guidelines)](https://dependabot.com)
```
