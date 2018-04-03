## On the Master branch:

Build system uses gcc 4.9 or higher (Tested version 4.9).

```shell
$ sudo apt-get install g++-4.9
```

Install libcurl 7.52.1 without ssl support. Kiwi build system requires curl libraries being installed. You can install libcurl in a desired location and refere to it using environment variables. We recommend using our precompiled <a href="https://github.com/Musicoll/Kiwi/issues/73">libcurl static library</a> attached to our github account.

```shell
# Download precompile curl 7.52.1 from github and extract the archive to desired location [curl-dir].
$ export KIWI_CURL_LIB=[curl-dir]/lib
$ export KIWI_CURL_INCLUDE=[curl-dir]/include

# To permanently set environment variable edit ~/.bashrc file.
$ echo export KIWI_CURL_LIB=[curl-dir]/lib >> ~/.bashrc
$ echo export KIWI_CURL_INCLUDE=[curl-dir]/include >>~/.bashrc
```

Kiwi also requires collborative library flip. Same process is used to retrieve flip precompiled libraries and points to them using environment variables. To download current flip-public version for linux please follow this<a href=http://developer.irisate.com.s3-website-us-east-1.amazonaws.com/files/flip-demo-linux-c47e41da05.tar.gz> link </a>.

```shell
# Download precomiled libraries from irisate website.
# Extract the archive to desire location [flip-dir].
$ export KIWI_FLIP_LIB=[flip-dir]/lib
$ export KIWI_FLIP_INCLUDE=[flip-dir]/include

# To permanently set environment variables edit ~/.bashrc file.
$ echo export KIWI_FLIP_LIB=[flip-dir]/lib/gcc >> ~/.bashrc
$ echo export KIWI_FLIP_INCLUDE=[flip-dir]/include >> ~/.bashrc
```

> If you the permanent environment variable close the terminal and reopen it.
Linux build also relies on other external libraries being installed.

```shell
sudo add-apt-repository ppa:webkit-team/ppa -y
sudo add-apt-repository ppa:ubuntu-toolchain-r-test -y
sudo apt-get update
sudo apt-get install libfreetype6-dev
sudo apt-get install libx11-dev
sudo apt-get install libxrandr-dev
sudo apt-get install libxinerama1
sudo apt-get install libxinerama-dev
sudo apt-get install libxcursor-dev
sudo apt-get install libasound2-dev
sudo apt-get install libgtk-3-dev
sudo apt-get install libwebkit2gtk-4.0-dev
```

## On the Develop branch:

Build system uses gcc 4.9 or higher (Tested version 4.9).

```shell
$ sudo apt-get install g++-4.9
```

Install **boost 1.63.0** without ssl support. Kiwi build system requires **boost** libraries being installed on mac. You can install **boost** in a desired location and refer to it using environment variables. Download boost_1_63_0 source code from boost [download page](http://www.boost.org/users/download/#history).

```shell
# extract archive and go to [boost-dir].
# Build boost staic library.
$ ./bootstrap.sh toolset=gcc link=static
$ ./b2 --with-system stage

# You can then define environment variables to enable kiwi to build against boost.
$ set KIWI_BOOST_INLCUDE=[boost-dir]
$ set KIWI_BOOST_LIB=[boost-dir]/stage/lib

# If you want to permanently set variables use following lines instead.
$ echo export KIWI_BOOST_INCLUDE=[bost-dir] >> ~/.bashrc
$ echo export KIWI_BOOST_LIB=[bost-dir]/stage/lib >> ~/.bashrc
```

Kiwi also requires collborative library flip. Same process is used to retrieve flip precompiled libraries and points to them using environment variables. To download current flip-public version for linux please follow this<a href=http://developer.irisate.com.s3-website-us-east-1.amazonaws.com/files/flip-demo-linux-c47e41da05.tar.gz> link </a>.

```shell
# Download precomiled libraries from irisate website.
# Extract the archive to desire location [flip-dir].
$ export KIWI_FLIP_LIB=[flip-dir]/lib
$ export KIWI_FLIP_INCLUDE=[flip-dir]/include

# To permanently set environment variables edit ~/.bashrc file.
$ echo export KIWI_FLIP_LIB=[flip-dir]/lib/gcc >> ~/.bashrc
$ echo export KIWI_FLIP_INCLUDE=[flip-dir]/include >> ~/.bashrc
```

> If you the permanent environment variable close the terminal and reopen it.
Linux build also relies on other external libraries being installed.

```shell
sudo add-apt-repository ppa:webkit-team/ppa -y
sudo add-apt-repository ppa:ubuntu-toolchain-r-test -y
sudo apt-get update
sudo apt-get install libfreetype6-dev
sudo apt-get install libx11-dev
sudo apt-get install libxrandr-dev
sudo apt-get install libxinerama1
sudo apt-get install libxinerama-dev
sudo apt-get install libxcursor-dev
sudo apt-get install libasound2-dev
sudo apt-get install libgtk-3-dev
sudo apt-get install libwebkit2gtk-4.0-dev
```