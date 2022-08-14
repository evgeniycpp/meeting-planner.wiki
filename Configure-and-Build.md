## CMake options
The following options could be used to control cmake:


## Installation instructions
Download and extract the latest release from https://github.com/userver-framework/userver

Follow the platforms specific instructions:

### General  
```bash
mkdir build && cd build
conan install .. -pr <your_conan_profile>
cmake -DCMAKE_BUILD_TYPE=<your_build_type> -DCMAKE_TOOLCHAIN_FILE=conan_toolchain.cmake ..
cmake -- build .
```


### Ubuntu 22.04 (Jammy Jellyfish) 
Install the build and test dependencies from ubuntu-22.04.md file, configure git:  
```bash 
sudo apt install $(cat scripts/docs/en/deps/ubuntu-22.04.md | tr '\n' ' ')
git config --global --add safe.directory $(pwd)/third_party/clickhouse-cpp
```

Build the userver:  
```bash 
mkdir build_release
cd build_release
cmake -DCMAKE_BUILD_TYPE=Release ..
make -j$(nproc)
```

## Run tests
To run tests and make sure that the application works fine, use the following command:

```bash
cd build_release
ctest -V
```