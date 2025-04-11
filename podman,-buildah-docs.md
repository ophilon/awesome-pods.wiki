### podman, buildah docs

The starting point to podman is the [official documentation](https://docs.podman.io/en/latest/). It's companion is the [buildah tool](https://buildah.io/). Unlike `docker buildx`, it is not a plugin, but separate package, useful for building OCI container images. It follows the traditional Dockerfile build approach, but adds some completely new way for creating images:

1. `buildah` supports both contexts - your local build environment and the container env., i.e. you can use your locally installed tools, .env variables to make binaries, copy them to or from container, run commands inside container, etc.
1. with `buildah` you can debug the image build process: run commands usually included in the Containerfile step by step, and commit result to image at final.

The latter link will give you much more info - blogs, tutorials, usage examples.
man, buildah docs

The starting point to podman is the [official documentation](https://docs.podman.io/en/latest/). It's companion is the [buildah tool](https://buildah.io/). Unlike `docker buildx`, it is not a plugin, but separate package, useful for building OCI container images. It follows the traditional Dockerfile build approach, but adds some completely new way for creating images:

1. `buildah` supports both contexts - your local build environment and the container env., i.e. you can use your locally installed tools, .env variables to make binaries, copy them to or from container, run commands inside container, etc.
1. with `buildah` you can debug the image build process: run commands usually included in the Containerfile step by step, and commit result to image at final.

The latter link will give you much more info - blogs, tutorials, usage examples.
