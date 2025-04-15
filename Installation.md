Inovesa is known to build on many Linux distributions (e.g. Arch, Debian, Ubuntu) as well as on recent MacOS releases. Windows compatibility is not tested.

# Install prerequisites

* Install a C++ compiler that supports C++14
* Install CMake

All dependencies will be checked using CMake. If you do not install optional dependencies, cmake will tell you that according features will not be available in you build.

For **Debian** (11.x) the following installs all dependencies, including the optional ones:

    apt install cmake g++ pkg-config libboost-all-dev libclfft-dev libfftw3-dev libglew-dev libglfw3-dev libhdf5-dev libopenimageio-dev libpng++-dev libxrandr-dev opencl-dev

For **Ubuntu** 20.04 the following installs all dependencies, including the optional ones:

    sudo apt install cmake g++ pkg-config libboost-all-dev libclfft-dev libfftw3-dev libglew-dev libglfw3-dev libhdf5-dev openimageio-dev libpng++-dev libxrandr-dev opencl-dev libxxf86vm-dev

For **Ubuntu** 22.04 the following installs all dependencies, including the optional ones:

    sudo apt install cmake g++ pkg-config libboost-all-dev libclfft-dev libfftw3-dev libglew-dev libglfw3-dev libhdf5-dev libopenimageio-dev libpng++-dev libxrandr-dev opencl-dev libxxf86vm-dev

For **Fedora** installation of the most important packages is done using:

    dnf install cmake gcc-c++ boost-devel fftw-devel hdf5-devel glew-devel

On **MacOS**, [Brew](https://brew.sh/) might be used to install all (including optional) dependencies. However, support for OpenCL and OpenGL is deprecated on MacOS.

    xcode-select --install
    brew tap homebrew/versionsscience
    brew update
    brew install cmake boost gdb glew fftw glfw3 png++ hdf5

On **Windows**, [vcpkg](https://docs.microsoft.com/en-us/cpp/vcpkg) should do the job.

    vcpkg install boost-filesystem boost-multi-array boost-program-options boost-system boost-test fftw3

Again, note that we only implement build tests for Linux. (The auto builds are using Ubuntu.) Last reports state that it can be rather hard to correctly resolve the dependencies on Windows systems.



# Build

## Quick variant

* Get the source code
  * Download an [Inovesa release](https://github.com/Inovesa/Inovesa/releases), and extract it.
  * For the development version, check out the Git repository:

    `git clone  https://github.com/Inovesa/inovesa.git`
    
    * For the latest stable commits (non released) check the `master` branch (default is `develop`)

* Go to source directory (e.g.):

    `cd inovesa`

* Run CMake

    `cmake .`

* Compile the code.
  `make -j 4`
  (The flag `-j` is for multi-treaded compilation. In the example, four threads are used. Inovesa itself will be multi-threaded depending on the availability of OpenCL, independent from the number of threads used here.)

# Test

* To check which version you have just compiled, run

  `./inovesa --version`

* To start Inovesa using a default configuration, just start it without any parameters. Starting from v0.14.0, state "--gui" for graphical output: `./inovesa --gui`

# OPENCL CPU runtime for intel

To use OPENCL on the CPU (not integrated GPU) the `intel-oneapi-runtime-opencl` package is required.

- Add the repositories following this link for [[yum/dnf]](https://www.intel.com/content/www/us/en/docs/oneapi/installation-guide-linux/2025-1/yum-dnf-004.html) or [[apt]](https://www.intel.com/content/www/us/en/docs/oneapi/installation-guide-linux/2025-1/apt-002.html)
- Then install the package `intel-oneapi-runtime-opencl`. 
- Compile Inovesa (if necessary: re-run cmake on a clean directory)