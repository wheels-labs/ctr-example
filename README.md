# ctr-example

An example Wheels container image, built with Buildah from a pinned base image.

## Check and build

```bash
wheels ctr check .
wheels ctr build .
```

## Use in a spot

```yaml
recipes:
  podman:
    containers:
      - name: main
        ctr: example@v0.0.1
```
