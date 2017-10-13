## On the Master branch:

Windows build uses Visual Studio 2015 as a project manager. Tested MSVC version is 19.0.

Windows will require the windows sdk being installed. Please go to <a href="https://www.microsoft.com/en-us/download/details.aspx?id=8279">
microsoft download page</a> to retrieve the sdk. Tested version on CI is v7.1A.

Install libcurl 7.52.1 without ssl support. Kiwi build system requires curl libraries being installed. You can install libcurl in a desired location and refere to it using environment variables. We recommend using our precompiled <a href="https://github.com/Musicoll/Kiwi/issues/73">curl static library</a> attached to our github account.

```shell
# Download precompiled curl 7.52.1 and extract the archives to desired locations [curl-dir-win32] and [curl-dir-x64].
# Set environment variable to set variable in local scope or use system configuration. Path to 64bit version and
# Win32 version are required.
$ set KIWI_CURL_LIB_WIN32=[curl-dir-win32]/lib/Release
$ set KIWI_CURL_INCLUDE_WIN32=[curl-dir-win32]/include
$ set KIWI_CURL_LIB_x64=[curl-dir-x64]/lib/Release
$ set KIWI_CURL_INCLUDE_x64=[curl-dir-x64]/include
```

Install flip. Kiwi build system requires flip libraries being installed. You can install flip in a desired location and refere to it using environment variables. We recommend using precompiled flip precompiled libraries. To download current flip-public version for windows please follow this<a href=http://developer.irisate.com.s3-website-us-east-1.amazonaws.com/files/flip-demo-windows-c47e41da05.zip> link </a>.

```shell
# Download precomiled libraries from irisate website.
# Exctract the archives to desired locations [flip-dir-win32] and[flip-dir-x64] and set variable before compiling.
$ set KIWI_FLIP_LIB_WIN32=[flip-dir-win32]/lib/VS2015/Win32/Release
$ set KIWI_FLIP_INCLUDE_WIN32=[curl-dir-win32]/include
$ set KIWI_FLIP_LIB_x64=[curl-dir-x64]/lib/Release/lib/VS2015/x64/Release
$ set KIWI_FLIP_INCLUDE_x64=[curl-dir-x64]/include
```

## On the Develop branch:

Windows build uses Visual Studio 2015 as a project manager. Tested MSVC version is 19.0.

Windows will require the windows sdk being installed. Please go to <a href="https://www.microsoft.com/en-us/download/details.aspx?id=8279">
microsoft download page</a> to retrieve the sdk. Tested version on CI is v7.1A.

Install **boost 1.63.0** without ssl support. Kiwi build system requires **boost** libraries being installed on mac. You can install **boost** in a desired location and refer to it using environment variables. Download boost_1_63_0 source code from boost [download page](http://www.boost.org/users/download/#history).

```shell
# extract archive and go to [boost-dir].
# Build x64 and win32 static library.
$ ./bootstrap.bat
$ ./b2 --toolset=msvc-14.0 -j4 --with-system --stagedir=stage64 variant=release architecture=x86 address-model=64 link=static
$ ./b2 --toolset=msvc-14.0 -j4 --with-system --stagedir=stage32 variant=release architecture=x86 address-model=32 link=static

# You can then define environment variables either locally or go into system setting to enable kiwi build.
$ set KIWI_BOOST_INLCUDE=[boost-dir]
$ set KIWI_BOOST_LIB_x64=[boost-dir]/stage64/lib
$ set KIWI_BOOST_LIB_WIN32=[boost-dir]/stage32/lib
```

Install flip. Kiwi build system requires flip libraries being installed. You can install flip in a desired location and refere to it using environment variables. We recommend using precompiled flip precompiled libraries. To download current flip-public version for windows please follow this<a href=http://developer.irisate.com.s3-website-us-east-1.amazonaws.com/files/flip-demo-windows-c47e41da05.zip> link </a>.

```shell
# Download precomiled libraries from irisate website.
# Exctract the archives to desired locations [flip-dir-win32] and[flip-dir-x64] and set variable before compiling.
$ set KIWI_FLIP_LIB_WIN32=[flip-dir-win32]/lib/VS2015/Win32/Release
$ set KIWI_FLIP_INCLUDE_WIN32=[curl-dir-win32]/include
$ set KIWI_FLIP_LIB_x64=[curl-dir-x64]/lib/Release/lib/VS2015/x64/Release
$ set KIWI_FLIP_INCLUDE_x64=[curl-dir-x64]/include
```