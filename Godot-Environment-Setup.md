# Download and build custom Godot version

1. Clone [this](https://github.com/johnfarrell/godot/tree/modelmaker) version of Godot into a seperate folder from your original Godot installation.
3. Make sure you switch to the `modelmaker` branch before building, that has the most recent version of the additions.
2. If you don't already have it installed, install the Mono JIT runtime from [here](https://www.mono-project.com/download/stable/). I use version 6.8.0 stable
3. Follow the instructions [here](https://docs.godotengine.org/en/3.2/development/compiling/compiling_with_mono.html) to build Godot from source with Mono enabled. This allows the use of C# in Godot projects.

When you're done the Godot version should say `v3.2.stable.mono.custom_build` in the top right of the project manager.

# Import RR-Godot

1. Clone this repository into a place of your choice.
2. Run Godot, and select `Import` in the righthand menu
3. Navigate to where you cloned RR-Godot and select the `.godot` file to import.
4. You should be able to open, build, and run the project. If there are build errors, it's most likely because there isn't really a stable version of this project right now and it's still in heavy development. Reach out to me if you have any questions about errors you get.
