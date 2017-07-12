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

## On Dev branch: