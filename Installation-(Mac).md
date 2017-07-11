## On the Master branch:

Mac build uses xcode projects. AppleClang tested version is 7.3.

Install **libcurl 7.52.1** without ssl support. Kiwi build system requires **curl** libraries being installed on mac. You can install **libcurl** in a desired location and refer to it using environment variables. We recommend using our precompiled [libcurl static library](https://github.com/Musicoll/Kiwi/issues/73) attached to our github repository.

```shell
# Download precompiled curl 7.52.1 and extract the archive to the desired location [curl-dir].
$ export KIWI_CURL_LIB=[curl-dir]/lib
$ export KIWI_CURL_INCLUDE=[curl-dir]/include

# You can also set permanently the environment variable in your ~/.bash_profile file using
$ echo export KIWI_CURL_LIB=[curl-dir]/lib >> ~/.bash_profile
$ echo export KIWI_CURL_INCLUDE=[curl-dir]/include >> ~/.bash_profile
```

Kiwi also requires the collaborative library **Flip**. Same process is used to retrieve flip precompiled libraries and point to them using environment variables. To download current flip-public version for mac please follow this [link](http://developer.irisate.com.s3-website-us-east-1.amazonaws.com/files/flip-demo-macos-c47e41da05.tar.gz).

```shell
# Download precomiled libraries from iristate website.
# Extract the archive to the desired location [flip-dir].
$ export KIWI_FLIP_LIB=[flip-dir]/lib
$ export KIWI_FLIP_INCLUDE=[flip-dir]/include

# You can also set permanently the environment variable in your ~/.bash_profile file using:
$ echo export KIWI_FLIP_LIB=[flip-dir]/lib >> ~/.bash_profile
$ echo export KIWI_FLIP_INCLUDE=[flip-dir]/include >> ~/.bash_profile
```

You should now be able to [compile Kiwi](Compilation).

---

## On the Develop branch: