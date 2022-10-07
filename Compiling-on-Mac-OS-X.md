## Requirements
* Mac OS X 10.6 or higher
* [Command Line Tools (choose the latest)](https://developer.apple.com/download/all/) or install Xcode through App Store.
* [Homebrew](http://mxcl.github.com/homebrew/)

You should install all mentioned requirements, in order.

## Installing needed libraries

```bash
brew install cmake git xquartz vcpkg
```

## Setting up vcpkg
```bash
git clone https://github.com/microsoft/vcpkg "$HOME/vcpkg"
export VCPKG_ROOT="$HOME/vcpkg"
```

## Cloning and compiling

```bash
git clone https://github.com/mehah/otclient.git
cd otclient
cmake -B build -S . -DCMAKE_TOOLCHAIN_FILE=~/vcpkg/scripts/buildsystems/vcpkg.cmake
cmake --build build
```

Now you can run the otclient output binary. It should be in the same directory:

```bash
./otclient
```