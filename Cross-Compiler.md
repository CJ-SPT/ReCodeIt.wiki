# Cross Compiler
![image](https://github.com/CJ-SPT/ReCodeIt/assets/161484149/98e45c95-5bb0-41ee-926b-5d4cf7761b55)

The cross compiler works in conjunction with the [manual re-mapper](https://github.com/CJ-SPT/ReCodeIt/wiki/Manual-Re%E2%80%90Mapper) to first, generate you a re-mapped reference, then cross compile your project back to the original reference. 

For now this process is a little clunky, ill improve it with a CLI that can be placed on the sys path to incorporate into the visual studio build environment later for rapid deployments. For now this should be treated as a WIP. Know the added steps you are getting into before using it.

It does this by cloning your project to a local cache. Using [Roslyn](https://github.com/CJ-SPT/ReCodeIt/wiki/Manual-Re%E2%80%90Mapper), It then parses through the [abstract syntax tree](https://en.wikipedia.org/wiki/Abstract_syntax_tree) and finds matching tokens in your code that should be converted to types the original assembly can understand. It then changes those types, writes the source file back to disk and compiles your code. All in a single click of the `Compile Project` button.

# Usage

- The first thing you need to do is create a project, to do so press `Create Project` once you fill in the 4 following things.
1. The location of the original assembly, just use the one in the programs folder: `SomeGame_Data\Managed\Assembly-Csharp.dll`
2. The output location of the re-mapped `dll` that you will reference in your project, typically set this to your dependencies folder.
3. The path to your projects solution file.
4. A build folder where you want the cross compiled dll placed.

The project will then be created once you press `Create Project`. ReCodeIt generates a project file in the solution folder of your projected called `ReCodeItProj.json` only ever edit this if you know what you are doing. Otherwise leave it alone and change things from inside of the application.

Once you've done the initial create project steps, you should never need to do anything again unless you move your solution, or assemblies. In which case just have your projected loaded and re-set the paths to the correct ones.

Now that you've created your project head over to the [manual re-mapper](https://github.com/CJ-SPT/ReCodeIt/wiki/Manual-Re%E2%80%90Mapper) to create mappings to use with your project.

We're back on the re-mapper screen now, make sure you have `Use Active Project Mappings` selected. it should show something like the following. 

![image](https://github.com/CJ-SPT/ReCodeIt/assets/161484149/56a07a15-5466-483f-b48f-ae2e8ba666aa)

`Project Mode` means we're editing remaps associated with the project file and not a free standing mapping file, as indicated by the text field.

Add all your remaps and generate your remapped reference from the `Cross Compiler` tab. It will re-map a new reference `dll` for you to use and place it in your chosen dependency directory.

Once ready to compile, press the `Compile Project` button and the built `dll` will be placed in the folder you specified.

# Notes/Warnings

- **DO NOT** generate your remap from the remap editor. only do so from the `Cross Compiler's` `Generate Remapped Reference` button. 
- **DO NOT** move, delete or in any way edit the `ReCodeItProj.json` file under any circumstances, you could have to set up your project all over again.
- You do not need to regenerate your remapped reference if you have not changed any mappings. It only needs done if you update your projects mappings.
- You do not need to build your original project in which you are writing code, ReCodeIt handles everything for you.
- You can right click on your project in visual studio, go toward and the bottom and find `Load Entire Dependency Tree` to reload your project and dependencies to refresh Intellisense after updating mappings.