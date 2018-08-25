### What does it do?
It publishes Docker images and optionally builds it from GitHub.
### When to use?
Once Dockerfiles' images' have to be published.
### How to use?
Option 1 is to be used if the Dockerfiles' images' are published by other CIs. Option 2 uses the integrated CI from Docker Hub to publish the images. Use option 2 if there are no relevant ARG instructions in the Dockerfile that need to be passed.

**Option 1: Disable automatic builds**
1. [Create an automated build](https://hub.docker.com/add/automated-build/gofunky/github/orgs/) from the repository in the correct Docker Hub organization
1. In the build settings, delete the triggers and disable automatic builds
1. Update the README
1. Give it a star

**Option 2: Use automatic builds**
1. [Create an automated build](https://hub.docker.com/add/automated-build/gofunky/github/orgs/) from the repository in the correct Docker Hub organization
1. Give it a star
### Badge code
```Markdown
[![Docker Pulls](https://img.shields.io/docker/pulls/gofunky/guidelines.svg)](https://hub.docker.com/r/gofunky/guidelines)
```
