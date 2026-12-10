---
### Title the install tools article with the name of the tool to be installed
### Include vendor name where appropriate
title: Chromium
description: Install Chromium on Arm Linux or ungoogled-chromium on Windows on Arm for browser development and testing.

### Optional additional search terms (one per line) to assist in finding the article
additional_search_terms:
- browser
- chromium

### Estimated completion time in minutes (please use integer multiple of 5)
minutes_to_complete: 10

author: Jason Andrews

### Link to official documentation
official_docs: https://www.chromium.org/Home/
ecosystem_dashboard: https://developer.arm.com/ecosystem-dashboard/linux?package=Chromium

weight: 4                       # Defines page ordering. Must be 1 for first (or only) page.
tool_install: false             # Set to true to be listed in main selection page, else false
multi_install: false            # Set to true if first page of multi-page article, else false
multitool_install_part: true    # Set to true if a sub-page of a multi-page article, else false
layout: installtoolsall         # DO NOT MODIFY. Always true for tool install articles
---

## How do I install Chromium?

Install Chromium from your distribution on Arm Linux. On Windows on Arm, use the native ARM64 installer for ungoogled-chromium, a community build with Google service integration disabled.

[The Chromium download page](https://www.chromium.org/getting-involved/download-chromium/) provides Chromium download options. 

{{% notice Account sync %}}
Google API keys are missing from Chromium, so you will not be able to sync information with your Google account.
{{% /notice %}}

### Linux

The best way to install Chromium on Arm Linux is to use the package manager for your distribution. 

To install Chromium on Linux:

{{< tabpane code=true >}}
  {{< tab header="Ubuntu" language="bash">}}
sudo apt install chromium-browser -y
  {{< /tab >}}
  {{< tab header="Debian" language="bash">}}
sudo apt install chromium -y
  {{< /tab >}}
  {{< tab header="Fedora" language="bash">}}
sudo dnf install chromium -y
  {{< /tab >}}
{{< /tabpane >}}

Depending on your version of Ubuntu, Chromium may be installed as a snap from the [Canonical Snap Store](https://snapcraft.io/). 

### Windows on Arm {#windows}

1. Open the [ungoogled-chromium downloads page](https://chromiumbuilds.org/builds/ungoogled-chromium/).
2. Under **Windows · ARM64**, select **Installer**. The installer comes from the ungoogled-chromium Windows project's GitHub releases. Its filename ends in `_installer_arm64.exe`.
3. Run the downloaded installer, then open the browser from the Start menu.

{{% notice Updates %}}
To update this installation, download and run a newer ARM64 installer.
{{% /notice %}}

{{% notice Video playback %}}
Certain types of videos don't play with Chromium. Video support is less than other browsers without DRM. 
{{% /notice %}}
