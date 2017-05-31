You can generate binary data for ressources with the `Scripts/ressource.py` script.
This script takes 2 optional arguments:
 - `-i / --input` : The ressources input directory, Default is `./Ressources/BinaryRes`.
 - `-o / --output` : The output directory in which the binary data files will be generated,
 Default is `./Client/Source/KiwiApp_Ressources`.

 ex:

 ```shell
 $ cd {kiwi_directory_path}
 # with default paths:
 $ python ./Scripts/ressource.py
 # or with custom paths
 $ python ./Scripts/ressource.py -i input/ressources/path -o output/binary/path
 ```