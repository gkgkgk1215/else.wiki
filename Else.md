# Install Open3D
* [Update Cmake](https://cmake.org/download/)

Download shell script from the website and run.

chmod +x /opt/cmake-3.*your_version*.sh (chmod makes the script executable)

sudo bash /opt/cmake-3.*your_version.sh* (you'll need to press y twice)

The script installs to /opt/cmake-3.*your_version* so in order to get the cmake command, make a symbolic link:

sudo ln -s /opt/cmake-3.*your_version*/bin/* /usr/local/bin

Test your results with cmake --version

* [Open3D from source](http://www.open3d.org/docs/release/compilation.html#ubuntu-macos)