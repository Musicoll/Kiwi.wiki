Before compiling Kiwi, configuration is needed using a python script. It uses cmake generator
to generate IDE project files. Windows uses visual studio generator, Mac uses xcode generator and
linux configure generates a makefile.

```shell
# Configure all platforms (for windows only) and configurations
$ python ./Scripts/configure.py
$ python ./Scripts/configure.py --help
usage: configure.py [-h] [-c {Debug,Release,All}]
optional arguments:
  -h, --help              show this help message and exit
  -c {Debug,Release,All}, --configuration {Debug,Release,All}
                          the chosen configuration to initialize either Release
                          or Debug
```

Once configured you can either open project in IDE or directly build the application using script build.py.
You can restrict the targets being built using -t argument, platform (windows only) using -p argument and build configuration
using -c argument.

```shell
$ python ./Scripts/build.py -c Release
$ python
usage: build.py [-h] [-c {Debug,Release}] [-t TARGET]
optional arguments:
  -h, --help            show this help message and exit
  -c {Debug,Release}, --configuration {Debug,Release}
                        the configuration that you wish to build either
                        Release or Debug
  -t TARGET, --target TARGET
                        specify the target to build. By default all targets
                        are built. ex: build.py -t Tests
```

Tests are executed as a post build command of aggregated target Tests. To execute tests one can
build Tests target using build.py or use IDE to build Tests.

```shell
$ python ./Scripts/build.py -c Release -t Tests
```