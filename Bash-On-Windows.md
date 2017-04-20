# Bash On Windows

## How to Install Bash on Windows 10

https://www.howtogeek.com/249966/how-to-install-and-use-the-linux-bash-shell-on-windows-10/

When prompted to set a user name, enter `root`. This should give you an account without a password.

## Install OpenGL and X Server, set environment variables

1. Install OpenGL
    ```shell
    sudo apt-get update
    sudo apt-get install libsm-dev \
                         libxrender-dev \
                         build-essential \
                         libgl1-mesa-dev \
                         mesa-utils \
                         mesa-common-dev
    sudo apt-get autoremove
    ```

2. Install [Xming X Server for Windows](https://sourceforge.net/projects/xming/).
3. Set environment variables.
    ```shell
    export DISPLAY=:0
    glxinfo | grep OpenGL
    export KMP_AFFINITY=disabled # per https://github.com/Microsoft/BashOnWindows/issues/785#issuecomment-238079769
    ```
4. Download and install `eman2.2.linux64.centos7.sh`.
5. Start X Server before running eman2.
