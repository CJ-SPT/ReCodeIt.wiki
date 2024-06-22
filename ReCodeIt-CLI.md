# ReCodeIt CLI Application

![image](https://github.com/CJ-SPT/ReCodeIt/assets/161484149/5e6cd3e0-b8ae-4bac-83a1-f4e4f47a2135)

The ReCodeIt CLI application is essentially a telephone between the core of ReCodeIt and the rest of your pc. It allows you to invoke the important features of ReCodeIt from anywhere in your console. Before using it, you **must** run the GUI application at-least once for initial settings to be created and registry paths stored. After that's complete you can move the CLI `ReCodeIt.exe` to a folder on your system path for global use.

# DeObfuscate Command

![image](https://github.com/CJ-SPT/ReCodeIt/assets/161484149/f805ae41-4d9e-4b6a-a845-538497e5a50b)

The DeObfuscate command takes an obfuscated .net assembly, run it through [de4dot](https://github.com/de4dot/de4dot) and places a cleaned dll in the folder the original assembly resided in. It has one parameter. The path to the assembly. The assemblies location, **MUST** contain all references that it needs in order to be resolved.

# ReMap Command

![image](https://github.com/CJ-SPT/ReCodeIt/assets/161484149/c9a20bba-362d-4caf-b516-107a9fee23be)

The ReMap command is used to take a set of generated remaps, either through manually building it with the json template, or with the GUI and re-target types to be of different kind. It has 4 parameters, the first 3 required, the last being optional.

- mappingjsonpath: This is the path to your mapping.json file
- assemblypath: this is the path to the assembly you wish to re-map. The folder must contain all references it needs in order to be resolved.
- publicize: The re-mapper will publicize all types, methods, and properties.
- rename: the re-mapper will rename all changed types variable names to be of the changed type name.

It will output a re-mapped and hollowed dll in folder the original dll resided in.

# Build Command

![image](https://github.com/CJ-SPT/ReCodeIt/assets/161484149/88deae00-4aee-48d0-adfb-d23db277a78b)

- TODO

# BuildRef Command

![image](https://github.com/CJ-SPT/ReCodeIt/assets/161484149/0e6b3ee1-003f-4196-8351-0d4095a301df)

- TODO
