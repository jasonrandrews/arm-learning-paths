---
title: Automate training and testing with GitHub Actions
weight: 4

### FIXED, DO NOT MODIFY
layout: learningpathall
---

## Run GitHub Actions workflows

Open your fork and select **Actions**. If GitHub asks you to enable workflows on the fork, enable them.

The training and testing workflows use the standard GitHub-hosted Linux Arm64 runner, `ubuntu-24.04-arm`. Both use the same [versioned Arm Neoverse PyTorch image](https://hub.docker.com/r/armlimited/pytorch-arm-neoverse/tags). The image includes PyTorch and TorchVision.

## Train the model

Open `.github/workflows/train-model.yml` in your fork. The workflow runs the training script and uploads the checkpoint as an artifact named `traffic_sign_net`.

```yaml
name: Train Model

on:
  workflow_dispatch:
  workflow_call:

jobs:
  train-model:
    name: Train the Model
    runs-on: ubuntu-24.04-arm
    container:
      image: armlimited/pytorch-arm-neoverse:r26.10-torch-2.15.0.dev20261001
      options: --user root
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      - name: Run training script
        run: python scripts/train_model.py
      - name: Upload Artifact
        uses: actions/upload-artifact@v4
        with:
          name: traffic_sign_net
          path: ${{ github.workspace }}/models/traffic_sign_net.pth
          if-no-files-found: error
          retention-days: 5
```

1. In **Actions**, select **Train Model**.
2. Select **Run workflow**, choose the branch with the example workflows, then select **Run workflow** again.
3. Open the run and check that it succeeds. Under **Artifacts**, confirm that `traffic_sign_net` appears.
4. Copy the training run ID from the run page URL. In a URL ending in `/actions/runs/123456789`, the run ID is `123456789`. Use the ID from your own run in the next step.

## Run the test workflow

Open `.github/workflows/test-model.yml` in your fork. The workflow takes the training run ID, downloads that run's checkpoint into `models/`, and uses it to check accuracy and profile inference.

```yaml
name: Test Model

on:
  workflow_dispatch:
    inputs:
      training_run_id:
        description: Run ID of a successful Train Model workflow
        required: true
        type: string
  workflow_call:
    inputs:
      training_run_id:
        description: Training run ID, defaults to the current run
        required: false
        type: string

permissions:
  actions: read
  contents: read

jobs:
  test-model:
    name: Test the Model
    runs-on: ubuntu-24.04-arm
    container:
      image: armlimited/pytorch-arm-neoverse:r26.10-torch-2.15.0.dev20261001
      options: --user root
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      - name: Download trained model
        uses: actions/download-artifact@v4
        with:
          name: traffic_sign_net
          path: models/
          run-id: ${{ inputs.training_run_id || github.run_id }}
          github-token: ${{ github.token }}
      - name: Run testing script
        shell: bash
        run: python -u scripts/test_model.py --model models/traffic_sign_net.pth | tee inference-report.txt
      - name: Upload inference report
        uses: actions/upload-artifact@v4
        with:
          name: inference-report
          path: inference-report.txt
```

1. In **Actions**, select **Test Model** and then **Run workflow**.
2. Choose the same branch and enter the training run ID in **Run ID of a successful Train Model workflow**.
3. Select **Run workflow** again. After the run succeeds, open **Run testing script** in the job log. You can also download the `inference-report` artifact.

The report contains the test-set accuracy and measurements for oneDNN enabled and disabled. Keep the training run ID for deployment. The checkpoint artifact is retained for five days.

Continue to compare the two inference measurements.
