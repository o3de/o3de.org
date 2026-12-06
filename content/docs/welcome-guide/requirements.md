---
linktitle: System Requirements
title: O3DE System Requirements
description: View the system requirements for development with Open 3D Engine (O3DE).
weight: 300
toc: true
---

**Open 3D Engine (O3DE)** has a minimum set of hardware and software requirements for development, as outlined in the following sections. In the [Software prerequisites and configuration](#software-prerequisites) section, each prerequisite is listed along with any specific configuration steps required.

## Hardware requirements

The following sections specify the minimum and recommended system hardware required to install or build **O3DE Editor** and related tools, and to develop O3DE projects.  RAM and free disk space requirements are dependent on the options that you select when configuring your project in O3DE.  Performance will vary based on the complexity of your project's levels.  

{{< note >}}
Building the engine from source requires 2GB _per thread_ in addition to your system's running requirements.  However, it is possible to limit the number of threads that are allocated to the build process.  

Installing the engine with the [pre-built installer](https://o3debinaries.org/download/windows.html) requires less disk space and RAM than building from source.
{{< /note >}}

### Minimum hardware specification

| Hardware Component | Minimum Required Specification                                                                                                                                                                                                                                                 |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| CPU                | Quad-core (4 cores) 64-bit x86-capable Intel or AMD processor, 2.5 GHz, with the SSE 4.1 SIMD instruction set                                                                                                                                                                  |
| RAM                | 16 GB RAM (8GB RAM may be acceptable if you limit the number of threads used for compilation)                                                                                                                                                                                  |
| GPU                | - DirectX 12 or Vulkan-compatible video card <br> - 2 GB VRAM <br> - Shader Model 6.2 (or Shader Model 6.3 to use raytracing features) <br> - NVIDIA GeForce GTX 1060, driver version 471.11 or later recommended _or_ <br> - AMD Radeon Pro 560 _or_ <br> - Intel HD 630 <br> |
| Hard Disk          | 40 GB (using the [pre-built installer](https://o3debinaries.org/download/windows.html)) _or_ 100+ GB (depending on project configuration) of free disk space                                                                                                                   |
| Display Device     | 1366 x 768 pixel screen resolution                                                                                                                                                                                                                                             |

### Recommended hardware specification

| Hardware Component | Minimum Recommended Specification                                                                                                                                                                                                                     |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CPU                | Hexa-core (6 cores) 64-bit x86-capable Intel or AMD processor, 2.5 GHz, supports the SSE 4.1 SIMD instruction set                                                                                                                                     |
| RAM                | 32 GB RAM                                                                                                                                                                                                                                             |
| GPU                | - DirectX 12 or Vulkan-compatible video card <br> - 6 GB VRAM <br> - Shader Model 6.2 (or Shader Model 6.3 to use raytracing features) <br> - NVIDIA GeForce GTX 16 Series, driver version 471.11 or later recommended _or_ <br> - AMD RX 5000 Series |
| Hard Disk          | SSD with 1 TB of free disk space                                                                                                                                                                                                                      |
| Display Device     | 1366 x 768 pixel screen resolution                                                                                                                                                                                                                    |

## Software prerequisites and configuration {#software-prerequisites}

Creating new projects or using the advanced development features of O3DE requires several software components depending on the operating system you are using. 

## Microsoft Windows

To use the O3DE Editor on Windows, **Windows 10 version 20H2 (10.0.19042)** or later is required.

The following instructions describe how to install the required additional software.

### Microsoft Visual Studio

The following versions of Visual Studio are supported:

+ [Microsoft Visual Studio 2019](https://learn.microsoft.com/en-us/visualstudio/releases/2019/release-notes) version **16.11.x**.
+ [Microsoft Visual Studio 2022](https://learn.microsoft.com/en-us/visualstudio/releases/2022/release-notes) version **17.3.x**.
+ [Microsoft Visual Studio 2026](https://learn.microsoft.com/en-us/visualstudio/releases/2026/release-notes) version **18.0.x**. (See CMake Note)


You can use any Microsoft Visual Studio license, including the Community edition.

In addition, **Windows 10 SDK** version at **10.0.19041.0** or later is required.

#### Visual Studio configuration

The default Visual Studio installation might not include all of the features that are required by O3DE. The following steps describe how to ensure that the necessary Visual Studio features are enabled:

1. Launch the **Visual Studio Installer**.

1. Choose **Modify** on the version of Visual Studio that you'll use with O3DE.
   {{< note >}}
   Make sure you are modifying an installation of Visual Studio [Community, Enterprise, Professional] and not a different product, such as Visual Studio Build Tools.
   {{< /note >}}

1. On the **Workloads** tab:
   + Select **Game development with C++**.
      + In the **Installation details** panel on the right, select a **Windows 10 SDK** version at **10.0.19041.0** or later.
   + Select **Desktop development with C++**.

1. Once you've completed your changes, choose the **Install** button in the lower right-hand corner, selecting your preferred download option.
  {{< note >}}
  If you've made changes to an existing installation, you might see a **Modify** button in the lower right corner of the options window instead.
  {{< /note >}}

After the install completes, you might be prompted to restart your system.

### Microsoft Visual Studio C++ Redistributable

You will also need the latest version of [Visual C++ Redistributable for Visual Studio](https://visualstudio.microsoft.com/downloads/#other-family), if it was not installed by the **Desktop development with C++** workload for Visual Studio. 

After installing the C++ redistributable, you might be prompted to restart your system.

### CMake

  {{< note >}}
  The 25.10.1 point release introduces support for Visual Studio 2026. But, users are required to use a more recent CMake version (4.2.0)
  {{< /note >}}

  {{< note >}}
  The O3DE prepackaged installer for Windows includes CMake 4.2.3. If you are using the installer, you do not need to install CMake separately.
  {{< /note >}}

  {{< important >}}
  CMake {{< versions/cmake >}} is the new recommended minimum version for O3DE. Older versions may still work for now, but this will become a mandatory minimum after the O3DE 26.05 release.
  {{< /important >}}

[CMake {{< versions/cmake >}} or later](https://cmake.org/download/#latest) is required to configure and build O3DE projects. We strongly recommend that you install the **Latest Release** from the CMake download page instead of a Release Candidate. During installation, select one of the options that adds CMake to the system PATH. This will save you from having to do this later.

   ![Add CMake to the system PATH during installation](/images/welcome-guide/requirements-cmake-install-add-to-path.png)

#### CMake configuration validation

Several O3DE CLI scripts require the `cmake.exe` command line tool to be available from a command line window. To see if this tool is on the system path, open a command prompt and use the `--version` command.

```cmd
cmake --version
```

If the current CMake version was not returned because CMake cannot be found, locate the `bin` folder in the CMake installation directory and add the path to that folder to the front of your Windows system `PATH` environment variable by doing the following:

1. Open the Windows Start menu.

1. Type "env" to search for environment variables. Choose **Edit system environment variables**.

1. Choose the **Environment Variables** button.

1. Select **Path** under **System variables**.

1. Choose the **Edit...** button.

1. Choose **New** to add a new path to the list and enter the full path to the CMake `bin` folder.

   ![Manually add CMake to the system PATH](/images/welcome-guide/requirements-cmake-add-to-path-manually.png)

1. (Recommended) Choose **Move Up** to move the path to the top of the list.

1. Choose **OK** to save your changes and close the windows that were opened.

1. Verify that `cmake` is on the system path by opening a new command line window and running `cmake --version` again.

## Linux

The primary Linux distribution for using the O3DE Editor is Ubuntu {{< versions/ubuntu >}}. 

{{< note >}}
Ubuntu on 64-bit ARMv8 processors is in an experimental stage.
{{< /note >}}

The following instructions describe how to retrieve and install the required software packages through Ubuntu's `apt` command-line utility.

### CMake {#linux-cmake}

{{< note >}}
The O3DE prepackaged installer for Linux includes CMake 4.2.3. If you are using the installer, you do not need to install CMake separately.
{{< /note >}}

{{< important >}}
CMake {{< versions/cmake >}} is the new recommended minimum version for O3DE. Older versions may still work for now, but this will become a mandatory minimum after the O3DE 26.05 release.
{{< /important >}}

[CMake {{< versions/cmake >}} or later](https://cmake.org/download/#latest) is required to configure and build O3DE projects. We strongly recommend that you install the **Latest Release** of CMake rather than the default one provided by your current Linux distribution. If CMake is already installed, but does not match the minimum version, you will need to remove it and install a more recent version.

Install CMake using the instructions for the version of Ubuntu that you have installed:

{{< tabs name="CMake install" >}}
{{% tab name="24.04 LTS" %}}

To install CMake {{< versions/cmake >}} or later, refer to the CMake [download page](https://cmake.org/download/#latest) or follow the instructions below to install it using the Kitware APT repository.

```shell
sudo apt remove --purge cmake -y
sudo apt update
sudo apt install -y software-properties-common apt-transport-https ca-certificates gnupg
sudo wget -O /usr/share/keyrings/kitware-archive-keyring.gpg https://apt.kitware.com/keys/kitware-archive-latest.asc
echo 'deb [signed-by=/usr/share/keyrings/kitware-archive-keyring.gpg] https://apt.kitware.com/ubuntu/ noble main' | sudo tee /etc/apt/sources.list.d/kitware.list
sudo apt update
sudo apt install -y cmake
```

{{% /tab %}}
{{% tab name="26.04 LTS" %}}

The default version of CMake on Ubuntu 26.04 LTS already satisfies the minimum requirement, so you can install it directly.

```shell
sudo apt update
sudo apt install -y cmake
```

{{% /tab %}}
{{< /tabs >}}

Once installed, verify that the version meets the minimum version criteria.

```shell
cmake --version
```

### Clang

O3DE requires [Clang {{< versions/clang >}} or later](https://clang.llvm.org/get_started.html) and the [GNU C++ Library](https://gcc.gnu.org/onlinedocs/libstdc++/) to compile all of the native C++ code.

Install Clang and the GNU C++ Library using the instructions for the version of Ubuntu that you have installed:

{{< tabs name="Clang install" >}}
{{% tab name="24.04 LTS" %}}

Install Clang {{< versions/clang >}} or later and the corresponding [GNU C++ Library](https://gcc.gnu.org/onlinedocs/libstdc++/).

```shell
sudo apt install -y libstdc++-12-dev clang clang++
```

{{% /tab %}}
{{% tab name="26.04 LTS" %}}

Install Clang {{< versions/clang >}} or later and the corresponding [GNU C++ Library](https://gcc.gnu.org/onlinedocs/libstdc++/).

```shell
sudo apt install -y libstdc++-12-dev clang clang++
```

{{% /tab %}}
{{< /tabs >}}

### Vulkan supported video drivers

In addition to the minimum hardware requirements for video cards for O3DE, Linux requires that the latest drivers for the video card are installed and enabled. Refer to the video card manufacturer's support page for instructions on how to do this.

### Wayland

{{< note >}}
Wayland is currently in an experimental stage and requires building from source to enable. At this time, Wayland support is limited to the **Game Launcher**. O3DE Editor support is planned for when O3DE migrates to Qt6.
{{< /note >}}

The compositor must support the Wayland protocols listed in the following table. Optional protocols are not required, but their absence may result in a reduced user experience. Qt may impose additional Wayland compositor requirements beyond those listed here.

You can use [Waycheck](https://flathub.org/en/apps/dev.serebit.Waycheck) to verify which protocols your compositor supports.

| Protocol            | Min Version | Required |
|---------------------|-------------|----------|
| Wayland seat        | v6          | Yes      |
| XDG shell           | v3          | Yes      |
| Pointer constraints | v1          | Yes      |
| Relative pointer    | v1          | Yes      |
| Cursor shape        | v2          | No       |
| XDG decor           | v1          | No       |
| XDG toplevel drag   | v1          | No       |


### Additional library dependencies

O3DE also requires some additional library packages to be installed:

* libglu1-mesa-dev
* libxcb-randr0-dev
* libxcb-xinerama0
* libxcb-xinput0
* libxcb-xinput-dev
* libxcb-xfixes0-dev
* libxcb-xkb-dev
* libxcb-keysyms1-dev
* libxkbcommon-dev
* libxkbcommon-x11-dev
* libfontconfig1-dev
* libpcre2-16-0
* zlib1g-dev
* mesa-common-dev
* libunwind-dev
* libzstd-dev
* pkg-config

You can download and install these packages through `apt`.

```shell
sudo apt install libglu1-mesa-dev libxcb-randr0-dev libxcb-xinerama0 libxcb-xinput0 libxcb-xinput-dev libxcb-xfixes0-dev libxcb-xkb-dev libxcb-keysyms1-dev libxkbcommon-dev libxkbcommon-x11-dev libfontconfig1-dev libpcre2-16-0 zlib1g-dev mesa-common-dev libunwind-dev libzstd-dev pkg-config libwayland-dev
```

Additional dependencies for building projects using a prebuilt O3DE engine (Wayland):

*   libwayland-dev
*   libwayland-cursor0
*   libwayland-bin

You can download and install these packages through `apt`.

```shell
sudo apt install libwayland-dev libwayland-cursor0 libwayland-bin
```

Additional dependencies for building O3DE from source (Wayland):

*   libwayland-dev
*   libwayland-cursor0
*   wayland-protocols
*   libwayland-bin

You can download and install these packages through `apt`.
```shell
sudo apt install libwayland-dev libwayland-cursor0 wayland-protocols libwayland-bin
```

### Ninja Build System (Optional)

By default, CMake uses Unix Makefiles for building O3DE. O3DE supports multiple build configurations (debug, profile, and release), which you specify when building O3DE. Unix Makefiles only supports single-configuration builds, so you must determine which configuration you want to build when you generate the project. All project builds are based on that configuration. In order to change the build configuration, you need to regenerate the project with the different configuration. This process restricts O3DE's support for multiple-configuration builds and slows down building workflows.

The Ninja build system is an alternative to Linux's default Unix Makefiles. The Ninja build system makes it easier to generate, configure, and build your project. With the Ninja build system, specifically [Ninja Multi-Config](https://cmake.org/cmake/help/latest/generator/Ninja%20Multi-Config.html), you can generate the project once and determine which configuration to build during build time. We recommend that you use this generator for O3DE development. You can install the Ninja build tool through `apt`.

```shell
sudo apt install ninja-build
```

## macOS

Support for developing on macOS is in an experimental stage, and only Apple Silicon (ARM64) Macs are supported; Intel-based Macs are not. At a minimum, you need macOS Sequoia (15) or later, Xcode {{< versions/xcode >}} or later with the Metal Toolchain, CMake {{< versions/cmake >}} or later, and a Metal-compatible video card that meets the hardware requirements above.

### Xcode and the Metal Toolchain {#macos-xcode}

O3DE compiles shaders with Apple's Metal compiler (`metal`), which is only available with the full **Xcode** application. The **Xcode Command Line Tools** alone are not sufficient: they provide `clang`, but not the Metal compiler.

1. Install [Xcode](https://apps.apple.com/app/xcode/id497799835) from the App Store or from [Apple Developer downloads](https://developer.apple.com/download/applications/). O3DE does not need any simulator platforms, so you can leave iOS, watchOS, tvOS, and visionOS unselected when Xcode first launches.

1. Make Xcode the active developer directory. If `xcode-select -p` prints `/Library/Developer/CommandLineTools`, command line tools such as `xcrun` cannot find the Metal compiler.

    ```shell
    sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
    ```

1. Starting with Xcode 26, the Metal Toolchain is a separate component that is not installed with Xcode. Download it with `xcodebuild`:

    ```shell
    xcodebuild -downloadComponent MetalToolchain
    ```

1. Verify that the Metal compiler is available:

    ```shell
    xcrun -f metal
    ```

If the Metal compiler is missing, the Asset Processor fails every shader job and the O3DE Editor stops during startup with an error such as `Could not compile asset 'Shaders/SimpleTextured.azshader'`. The shader job logs in `<project>/user/log/JobLogs/Shaders/` report one of the following errors:

```
MslToAir: xcrun: error: unable to find utility "metal", not a developer tool or in PATH
```

```
error: cannot execute tool 'metal' due to missing Metal Toolchain; use: xcodebuild -downloadComponent MetalToolchain
```

After installing the Metal Toolchain, restart the Asset Processor so that it processes the failed shader jobs again.

### CMake {#macos-cmake}

[CMake {{< versions/cmake >}} or later](https://cmake.org/download/#latest) is required to configure and build O3DE projects. You can install it from the CMake download page or with [Homebrew](https://brew.sh/):

```shell
brew install cmake
```

Verify that the version meets the minimum version criteria:

```shell
cmake --version
```
