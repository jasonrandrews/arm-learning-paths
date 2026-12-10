---
title: Optimize MLOps with Arm-hosted GitHub Runners
description: Learn how to set up Arm-hosted GitHub runners and train PyTorch ML models using the German Traffic Sign Recognition Benchmark dataset with automated workflows.

minutes_to_complete: 60

who_is_this_for: This is an introductory topic for software developers interested in automation for Machine Learning (ML) tasks.

learning_objectives:
    - Set up an Arm-hosted GitHub runner.
    - Train and test a PyTorch ML model with the German Traffic Sign Recognition Benchmark (GTSRB) dataset.
    - Compare inference performance for the same PyTorch model with oneDNN enabled and disabled.
    - Containerize an ML model and publish the image to Docker Hub.
    - Automate steps in an ML workflow using GitHub Actions.

prerequisites:
    - A GitHub account that can run Actions in a public fork
    - A Docker Hub account and an access token that can push images
    - Familiarity with the concepts of ML and continuous integration and deployment (CI/CD)

# START generated_summary_faq
generated_summary_faq:
  template_version: summary-faq-v3
  generated_at: '2026-09-10T22:05:08Z'
  generator: ai
  ai_assisted: true
  ai_review_required: true
  model: gpt-5
  prompt_template: summary-faq-v3
  source_hash: 9921be6d22cb7753386f413c84cbb616dc59c8e32c22f03ca3c78d1c7d654d5e
  summary_generated_at: '2026-09-10T22:05:08Z'
  summary_source_hash: 9921be6d22cb7753386f413c84cbb616dc59c8e32c22f03ca3c78d1c7d654d5e
  faq_generated_at: '2026-09-10T22:05:08Z'
  faq_source_hash: 9921be6d22cb7753386f413c84cbb616dc59c8e32c22f03ca3c78d1c7d654d5e
  summary: >-
    You'll automate training, testing, and deployment on Arm64 with GitHub Actions. Train a
    traffic sign classifier and save its checkpoint as a workflow artifact. Measure inference
    with oneDNN enabled and disabled, then publish an Arm64 container that serves predictions.
    Finally, run the stages together in a single workflow.
  faqs:
  - question: Where should I fork the example repository to use Arm-hosted GitHub runners?
    answer: >-
      Create a public fork in your GitHub account to use the standard `ubuntu-24.04-arm` runner.
      Enable GitHub Actions in the fork if GitHub prompts you.
  - question: How do I know that training produced a model?
    answer: >-
      Open the successful **Train Model** run in **Actions** and look for the `traffic_sign_net`
      artifact. Copy that run ID to use for standalone testing and deployment.
  - question: How does the test workflow compare inference performance?
    answer: >-
      Run **Test Model** with your training run ID. The test script measures the same batch
      using the same PyTorch image with oneDNN enabled and disabled.
  - question: Where do I find the inference performance results?
    answer: >-
      Open **Run testing script** in the job log or download the `inference-report` artifact.
      Compare the median batch inference time for each oneDNN setting.
  - question: Which Docker Hub secrets does deployment need?
    answer: >-
      Add `DOCKER_USERNAME` with your Docker Hub username and `DOCKER_PASSWORD` with a Docker Hub
      access token that can push images. Add both under **Settings** > **Secrets and variables** > **Actions**.
# END generated_summary_faq

author:
    - Pareena Verma
    - Annie Tallund

generate_summary_faq: false
rerun_summary: false
rerun_faqs: false

### Tags
skilllevels: Introductory
subjects: CI-CD
armips:
    - Neoverse
tools_software_languages:
    - Python
    - PyTorch
    - oneDNN
    - GitHub
operatingsystems:
    - Linux

further_reading:
    - resource:
        title: Arm64 on GitHub Actions - Powering faster, more efficient build systems
        link: https://github.blog/news-insights/product-news/arm64-on-github-actions-powering-faster-more-efficient-build-systems/
        type: blog
    - resource:
        title: PyTorch oneDNN backend
        link: https://docs.pytorch.org/docs/stable/notes/mkldnn.html
        type: documentation
    - resource:
        title: Streamlining your MLOps pipeline with GitHub Actions and Arm64 runners
        link: https://github.blog/enterprise-software/ci-cd/streamlining-your-mlops-pipeline-with-github-actions-and-arm64-runners/
        type: blog

### FIXED, DO NOT MODIFY
# ================================================================================
weight: 1                       # _index.md always has weight of 1 to order correctly
layout: "learningpathall"       # All files under learning paths have this same wrapper
learning_path_main_page: "yes"  # This should be surfaced when looking for related content. Only set for _index.md of learning path content.
---
