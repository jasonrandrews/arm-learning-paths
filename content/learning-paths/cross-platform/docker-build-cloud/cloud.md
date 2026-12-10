---
title: "Setup and build images with Docker Build Cloud"

weight: 2

layout: "learningpathall"
---

## Methods to build multi-architecture container images

Building multi-architecture container images is challenging for complex projects. 

There are two common ways to build multi-architecture images, and both are explained in [Learn how to use Docker](/learning-paths/cross-platform/docker/).

The first method is to use instruction emulation. You can learn about this method in [Build multi-architecture images with Docker buildx](/learning-paths/cross-platform/docker/buildx/). The drawback of emulation is slow performance, especially for complex builds which involve tasks such as compiling large C++ applications. 

The second method is to use multiple machines, one for each architecture, and then join the images to make a multi-architecture image using Docker manifest. You can learn about this method in [Use Docker manifest to create multi-architecture images](/learning-paths/cross-platform/docker/manifest/). The drawback of using a manifest is complexity as multiple machines are required to execute a multi-step process. 

Docker Build Cloud provides a way to create multi-architecture images with higher performance and lower complexity compared to the two methods described above. With Docker Build Cloud you don't need to worry about extra hardware, instruction emulation, or joining images together manually. Docker Build Cloud is a cloud service that takes care of everything, transparently. 

## Before you begin

You can use any computer running Docker to complete this Learning Path.

To confirm that Docker is installed, run the following command:

```console
docker run hello-world
```

If Docker is installed and working, you will see the following message:

```output
Hello from Docker!
This message shows that your installation appears to be working correctly.
<extra output omitted>
```
         
{{% notice Note %}}
If you do not see the message above, go to [Installing Docker](/install-guides/docker/) and follow the instructions to complete the installation.
{{% /notice %}}

You also need a Docker Hub account with access to Docker Build Cloud. Docker Pro, Team, and Business include access. If you have Docker Personal, you can use the seven-day free trial for this Learning Path. To start the trial, sign in to the [Docker Build Cloud dashboard](https://app.docker.com/build/) and follow the prompts. See [Docker's Build Cloud access options](https://docs.docker.com/build-cloud/#get-docker-build-cloud) for details.

It may help to review the first two sections of [Learn how to use Docker](/learning-paths/cross-platform/docker/) so that you are familiar with the basics before trying Docker Build Cloud.

## Create a Cloud Builder

Sign in to the [Docker Build Cloud dashboard](https://app.docker.com/build/) with your Docker account.

Click on `Create new cloud builder`. The button is shown in the screen shot below.

Enter a name for the builder. For example, `cloud-builder1`.

It will take a few minutes to create the new builder but it will appear on your dashboard with a green check mark next to `Enabled` as shown below:

![Screenshot of Docker Build Cloud dashboard showing the newly created cloud-builder1 with a green check mark next to Enabled status, indicating the builder is ready to use#center](_images/cloud-builder.png)

## Add the builder on your local machine

Open a terminal on your local computer and log in with your Docker ID and password (or Personal Access Token (PAT)).

```console
docker login
```

Connect to the cloud builder from your local machine. Replace `username` with the Docker Hub namespace that owns the builder. Use your Docker ID for a personal builder or the organization name for an organization builder.

```console
docker buildx create --use --driver cloud username/cloud-builder1
```

If Buildx reports that it can't find the `cloud` driver, run `docker buildx version` to check your client version. Docker Engine users need Buildx 0.37.0 or later. See [Docker Build Cloud setup](https://docs.docker.com/build-cloud/setup/#use-docker-build-cloud-without-docker-desktop) for installation instructions, then retry the builder connection.

## Display the new cloud builder

Confirm the builder is available using the `ls` command:

```console
docker buildx ls
```

You will see a new builder listed:

```output
NAME/NODE                     DRIVER/ENDPOINT                           STATUS  BUILDKIT PLATFORMS
cloud-username-cloud-builder1 * cloud
  linux-arm64                 cloud://username/cloud-builder1_linux-arm64 running v0.12.5  linux/arm64*
  linux-amd64                 cloud://username/cloud-builder1_linux-amd64 running v0.12.5  linux/amd64*, linux/amd64/v2, linux/amd64/v3, linux/amd64/v4
```

Your cloud builder is now ready to use. 

## Build a Docker image from a Dockerfile

Use a text editor to create a new file named `Dockerfile` with the following contents:

```dockerfile
FROM ubuntu:latest
CMD echo -n "Architecture is " && uname -m
```

Build the image with the new cloud builder (substituting your Docker ID or Organization for `username`): 

```console 
docker buildx build --builder cloud-username-cloud-builder1 --tag cloud-build-test .
```

When the build completes, you will have an image for the architecture of your local computer.

```console
docker images
```

The output shows the following image:

```output
REPOSITORY         TAG       IMAGE ID       CREATED        SIZE
cloud-build-test   latest    ec5a0a70e7d3   2 weeks ago    69.2MB
hello-world        latest    ee301c921b8a   9 months ago   9.14kB
```

{{% notice Note %}}
The commands below are for the Arm architecture. If you have another architecture, you can change the `--platform` argument to match your architecture. 
{{% /notice %}}

Run the new image and it will print the architecture of your local machine.

```console
docker run --rm cloud-build-test
```

The output is:

```output
Architecture is aarch64
```

The image created is for the architecture of your computer.

You can build an image for a different architecture using the cloud builder.

Replace `username` with your Docker ID or Organization in the commands as needed.

For example:

```console 
docker buildx build --platform linux/amd64 --builder cloud-username-cloud-builder1 --tag cloud-build-test .
```

The new image replaces the one on your local computer. 

To run it, specify the architecture it was built for:

```console
docker run --platform linux/amd64 --rm cloud-build-test
```

The output is now:

```output
Architecture is x86_64
```

If you get an error and you are using Docker Engine on Linux, you may need to enable instruction emulation.

```console
sudo apt-get install qemu-user-static -y
```

## Multi-architecture build

Build one image for both Linux Arm64 and x86-64. Use `--push` to publish the result to Docker Hub. Replace `username` in the builder name with the namespace that owns your builder, and replace it in the image tag with the namespace you can push to.

```console
docker buildx build --platform linux/arm64,linux/amd64 --builder cloud-username-cloud-builder1 --tag username/cloud-build-test --push .
```

Inspect the published image. Look for entries for both `linux/arm64` and `linux/amd64`.

```console
docker buildx imagetools inspect username/cloud-build-test
```

If Docker reports a build limit, check your trial or plan usage in the [Docker Build Cloud dashboard](https://app.docker.com/build/). You can also build a single platform by specifying only `linux/arm64`.

Using a cloud service simplifies multi-architecture builds and shortens build time for complex images.
