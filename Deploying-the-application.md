
Although a Docker image is built by the CI pipeline, and the integration tests are run against this container, the app is currently deployed to Vercel without using the container. In both cases, it runs on Node version 20.x. This was done due to Vercel offering a very good developer experience with no cost for us while developing, however we have also maintained the image to make sure a cost-efficient scalable deployment alternative exists.

#### Currently deployed enviroments
Production: https://iot-esg-app.vercel.app/

Staging: https://iot-esg-app-staging.vercel.app/
