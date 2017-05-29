Mac build uses xcode projects. AppleClang tested version is 7.3.

Install libcurl 7.52.1 without ssl support. Kiwi build system requires curl libraries being installed on mac. You can install libcurl in a desired location and refere to it using environment variables. We recommend using our precompiled <a href="https://github.com/Musicoll/Kiwi/issues/73">libcurl static library</a> attached to our github account.

```shell
# Download precompiled curl 7.52.1 from and extract the archive to desired location [curl-dir].
$ export KIWI_CURL_LIB=[curl-dir]/lib
$ export KIWI_CURL_INCLUDE=[curl-dir]/include

# To permanently set environment variable edit ~/.bash_profile file.
$ echo export KIWI_CURL_LIB=[curl-dir]/lib >> ~/.bash_profile
$ echo export KIWI_CURL_INCLUDE=[curl-dir]/include >> ~/.bash_profile
```

Kiwi also requires collaborative library flip. Same process is used to retrieve flip precompiled libraries and point to them using environment variables. To download current flip-public version for mac please follow this<a href=http://developer.irisate.com.s3-website-us-east-1.amazonaws.com/files/flip-demo-macos-c47e41da05.tar.gz> link </a>.

```shell
# Download precomiled libraries from iristate website.
# Extract the archive to desired location [flip-dir].
$ export KIWI_FLIP_LIB=[flip-dir]/lib
$ export KIWI_FLIP_INCLUDE=[flip-dir]/include

# To permanently set environment variables, edit ~/.bash_profile file.
$ echo export KIWI_FLIP_LIB=[flip-dir]/lib >> ~/.bash_profile
$ echo export KIWI_FLIP_INCLUDE=[flip-dir]/include >> ~/.bash_profile
```