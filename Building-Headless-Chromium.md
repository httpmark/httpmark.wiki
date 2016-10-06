**This is very likely not needed anymore since we're currently using a regular Chrome binary with XVFB**

Since Lambdas run on [AWS Linux](https://aws.amazon.com/amazon-linux-ami/), we want to build Chromium on that distribution to rule out any cross-compatibility issues if we were to instead build on another.

For this reason, a [Docker image of AWS Linux](https://hub.docker.com/r/jameshopkins/aws_linux/) has been built so Chromium can be built locally.

## Setup
The image itself was built in an AWS Linux AMI environment since the `yum` repos are only available there. The image itself is pretty light, but it includes `git` and some other necessities. If you need to add to it, you'll need to push it up and run it within an AWS Linux AMI, install the dependencies, and re-export it.

1. Pull down the image from the repo and create a container from it.
   ```bash
   docker pull aws_linux && docker run -it aws_linux /bin/bash
   ```

2.  In the new shell, add the necessary build tools.
    ```bash
    # Install the build tools
    git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
    # Add them to your path
    echo "export PATH=$PATH:/home/ec2-user/depot_tools" >> ~/.bash_profile && source ~/.bash_profile
    ```

3. Setup the build
   ```bash
   # Create the build directory
   mkdir Chromium && cd Chromium

   # Fetch the Chromium source. This will take ages, and unfortunately you get no progress report from stdout :(
   fetch --no-history chromium

   # Create an output directory
   cd src && mkdir -p out/Release

   # Create a build arguments file
   echo 'import("//build/args/headless.gn")\nis_debug = false\nis_component_build = false' >> out/Release/args.gn

   # Generate Ninja build files
   gn gen out/Release

   # Kick off the build
   ninja -C out/Release headless_shell

   # Verify the build was successful
   out/Headless/headless_shell http://www.example.com
```
