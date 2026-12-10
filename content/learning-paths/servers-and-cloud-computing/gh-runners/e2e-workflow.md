---
title: End-to-end MLOps workflow
weight: 7

### FIXED, DO NOT MODIFY
layout: learningpathall
---

## Run the end-to-end workflow

The **Train, Test and Deploy Model** workflow calls the same workflows you ran individually. Open `.github/workflows/train-test-deploy-model.yml` in your fork to see how the jobs depend on one another.

```yaml
name: Train, Test and Deploy Model

on:
  workflow_dispatch:

permissions:
  actions: read
  contents: read

jobs:
  train-model:
    uses: ./.github/workflows/train-model.yml

  test-model:
    needs: train-model
    uses: ./.github/workflows/test-model.yml

  deploy-to-dockerhub:
    needs: test-model
    uses: ./.github/workflows/deploy-model.yml
    secrets:
      DOCKER_USERNAME: ${{ secrets.DOCKER_USERNAME }}
      DOCKER_PASSWORD: ${{ secrets.DOCKER_PASSWORD }}
```

The training job uploads the checkpoint as `traffic_sign_net`. The test job downloads that artifact and saves an inference report. After the test succeeds, the deployment job downloads the same checkpoint and publishes the image. The checkpoint travels between jobs as a workflow artifact.

In **Actions**, select **Train, Test and Deploy Model**, then **Run workflow**. Choose your branch and run the workflow. This workflow uses the Docker Hub secrets you configured for deployment.

Check that all three jobs succeed. In the completed run, open the inference report to review accuracy and timing, and confirm the image was published to Docker Hub. You can run the image and call the prediction endpoint using the commands in the deployment section.
