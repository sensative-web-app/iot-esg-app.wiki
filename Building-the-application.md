The application is written in TypeScript with Next.js and runs on Node.js version 20.x. It can be built with Docker or Podman (the CI uses Podman) using the Dockerfile:

```bash
$ podman build -t app .
$ podman run -it --rm --publish=3000:3000 --env-file=env.txt app
```

In the above example, `env.txt` defines various environment variables as described in [Configuration](Configuration).

A pre-built image (built by the CI pipeline) can be downloaded from the GitHub container repository:

```bash
$ podman login ghcr.io/sensative-web-app/iot-esg-app
...
$ podman run -it --rm  --publish=3000:3000 --env-file=env.txt ghcr.io/sensative-web-app/iot-esg-app:staging
```