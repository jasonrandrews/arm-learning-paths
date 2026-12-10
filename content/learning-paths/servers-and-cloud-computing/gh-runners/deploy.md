---
title: Deploy the application as a container
weight: 6

### FIXED, DO NOT MODIFY
layout: learningpathall
---

## Containerize the model

Use your `traffic_sign_net` training artifact to build an Arm64 image that serves predictions over HTTP. The repository Dockerfile uses the same versioned PyTorch image as the training and testing workflows. It copies the trained checkpoint, installs the API dependencies, and starts Uvicorn on port 8000.

```dockerfile
# Use the same Arm PyTorch image as the training and testing workflows
FROM armlimited/pytorch-arm-neoverse:r26.10-torch-2.15.0.dev20261001

# Set the working directory
WORKDIR /app

# Copy the necessary files
COPY models/traffic_sign_net.pth /app/models/traffic_sign_net.pth
COPY scripts/ /app/scripts/
COPY test-img.png /app/

# Install any additional dependencies
RUN python -m pip install --no-cache-dir fastapi uvicorn python-multipart

# Expose the port the app will run on
EXPOSE 8000

# Specify the command to run the model server
CMD ["uvicorn", "scripts.serve_model:app", "--host", "0.0.0.0", "--port", "8000"]
```

The [FastAPI application](https://github.com/jasonrandrews/gh_armrunner_mlops_gtsrb/blob/main/scripts/serve_model.py) loads the trained checkpoint. Its FastAPI `/predict/` endpoint accepts an uploaded image and returns a GTSRB class ID.

## Publish the image to Docker Hub

In your fork, open **Settings** > **Secrets and variables** > **Actions**. Add these repository secrets.

- `DOCKER_USERNAME` with your Docker Hub username
- `DOCKER_PASSWORD` with a Docker Hub access token that can push images to your account

Under **Actions**, select **Deploy to Docker Hub**, then **Run workflow**. Use the same branch and training run ID as in the test workflow. The job downloads the trained checkpoint into `models/` before building the image. Confirm the run succeeded and check for `gtsrb-image:latest` in your Docker Hub account.

## Run the application

On an Arm Linux machine with Docker installed, set `DOCKER_USERNAME` to your Docker Hub username and start the container.

```bash
DOCKER_USERNAME=your-docker-username
docker run --rm -d --name gtsrb -p 127.0.0.1:8000:8000 "${DOCKER_USERNAME}/gtsrb-image:latest"
```

If your Docker Hub repository is private, sign in with `docker login` first.

## Test the API with a traffic sign image

Download `test-img.png` from your fork and save it in your current directory. Send it to the prediction endpoint.

```bash
curl --fail-with-body -F 'file=@test-img.png;type=image/png' http://localhost:8000/predict/
```

The API returns a JSON object with an integer `predicted_class`. The value depends on the model checkpoint. Stop the container when you finish.

```bash
docker stop gtsrb
```

Continue to run training, testing, and deployment in one workflow.
