---
title: MLOps background
weight: 2

### FIXED, DO NOT MODIFY
layout: learningpathall
---

## Overview 

In this Learning Path, you will learn how to automate an MLOps workflow using Arm-hosted GitHub runners and GitHub Actions. 

You will perform the following tasks:
- Train and test a neural network model with PyTorch.
- Compare model inference time with oneDNN enabled and disabled.
- Containerize the model and save it to Docker Hub.
- Deploy the container image and use API calls to access the model.

## GitHub Actions

GitHub Actions is a platform that automates software development workflows, which includes Continuous Integration and Continuous Delivery (CI/CD). 

Every repository on GitHub has an **Actions** tab as shown below:

![#actions-gui](images/actions-gui.png)

GitHub Actions runs workflow files to automate processes. Workflows run when specific events occur in a GitHub repository. 

[YAML](https://yaml.org/) defines a workflow. 

Workflows specify:

* How a job is triggered.
* The running environment.
* The commands to run. 

The machine running the workflows is called a _runner_.

## Arm-hosted GitHub runners

Hosted GitHub runners are provided by GitHub, so you do not need to set up and manage cloud infrastructure. Arm-hosted GitHub runners use the Arm architecture so you can build and test software without the necessity for cross-compiling or instruction emulation.

Arm-hosted GitHub runners enable you to:

* Optimize your workflows.
* Reduce cost.
* Improve energy consumption. 

Additionally, the Arm-hosted runners are preloaded with essential tools, which makes it easier for to develop and test your applications.

Use the standard Linux Arm64 runner label `ubuntu-24.04-arm` in your workflow's `runs-on` field. GitHub provides standard Arm64 runners for public repositories. See the [GitHub-hosted runners reference](https://docs.github.com/en/actions/reference/runners/github-hosted-runners) for availability and limits.

This example runs a job on the standard Arm64 runner.

```yaml
name: Example workflow
on:
  workflow_dispatch:
jobs:
  example-job:
    name: Example Job
    runs-on: ubuntu-24.04-arm
    steps:
      - name: Check the architecture
        run: uname -m
```

The architecture check prints `aarch64`.

## Machine Learning Operations (MLOps)

Machine learning use cases require reliable workflows to maintain both performance and quality of output. 

There are tasks that can be automated in the ML lifecycle, such as: 
- Model training and retraining.
- Model performance analysis.
- Data storage and processing.
- Model deployment.

Developer Operations (DevOps) refers to good practices for collaboration and automation, including CI/CD. MLOps describes the area of practice where the ML application development intersects with ML system deployment and operations.

## German Traffic Sign Recognition Benchmark (GTSRB)

This Learning Path explains how to train and test a PyTorch model to perform traffic sign recognition. 

You will learn how to use the GTSRB dataset to train the model. The dataset is free to use under the [Creative Commons](https://creativecommons.org/publicdomain/zero/1.0/) license. It contains thousands of images of traffic signs found in Germany. It has become a well-known resource to showcase ML applications. 

The GTSRB dataset is also effective for measuring model accuracy and comparing inference performance.

Continue to the next section to learn how to set up an end-to-end MLOps workflow using Arm-hosted GitHub runners.
