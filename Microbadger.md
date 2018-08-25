### What does it do?
It creates badges from the labels of a Docker build.
### When to use?
Once Docker images are built and pushed to a repository.
### How to use?
1. [Add labels](https://microbadger.com/labels) to the Dockerfile and CI
1. Visit https://microbadger.com/images/gofunky/{repository}
1. (Optional) Get the webhook and install it in the Docker Hub
1. Get the badges and add them to the README
### Badge code
```Markdown
[![Microbadger Version](https://images.microbadger.com/badges/version/gofunky/guidelines.svg)](https://microbadger.com/images/gofunky/guidelines "Docker Version")
[![Microbadger Layers](https://images.microbadger.com/badges/image/gofunky/guidelines.svg)](https://microbadger.com/images/gofunky/guidelines "Docker Layers")
```