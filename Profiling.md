Aura comes with a small utility class ([source code and API](https://github.com/MoritzBrueckner/aura/blob/master/Sources/aura/utils/Profiler.hx)) for profiling the code. For now, this class is limited to the hxcpp target where it provides some bindings for the [Optick](https://www.optick.dev/) profiler.

## Optick Integration

1. Download Optick and put its `src` directory in a new `Libraries/Optick` folder relative to your project.
2. In that folder, create a _kincfile.js_ and copy the following code to it:<br><br>
   ```js
   let project = new Project("Optick");

   project.addFile("src/**");
   project.addIncludeDir("src");

   project.addDefine("OPTICK_ENABLE_GPU=0");

   resolve(project);
   ```
3. In your project's _khafile.js_, add the following entry _before_ adding the Aura subproject:<br><br>
   ```js
   process.env["AURA_OPTICK_PATH"] = path.join(__dirname, project.localLibraryPath, 'Optick');
   ```
   Comment or remove this line to disable Optick in your hxcpp builds. If Optick is enabled, an `AURA_WITH_OPTICK` define is set.