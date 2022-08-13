Aura can be configured by a set of defines that enable or disable certain blocks of code at compile-time. You can set the defines in your project's khafile.js:

```javascript
// Set a valueless define:
project.addDefine("AURA_DEBUG");

// Set a define with a value:
project.addDefine("AURA_ASSERT_LEVEL=Error");
```

## List of Defines

The following list contains all defines that are meant to be set by the user.

>  There exist more defines that are automatically set during compilation that are listed in other places:
> - [Backend specific defines](https://github.com/MoritzBrueckner/aura/blob/master/Backends/readme.md#defines)
> - [Profiling](https://github.com/MoritzBrueckner/aura/wiki/Profiling#optick-integration)

---

- <a id="AURA_ASSERT_LEVEL" href="#AURA_ASSERT_LEVEL">`AURA_ASSERT_LEVEL`</a>:
  The minimum level for assertions to include in the build output, assertions below this level are completely ignored and are not included in the build output.
  - Values:
    - `Debug`
    - `Warning`
    - `Error`
    - `Critical` (default)
    - `NoAssertions`
  - Targets: all

- <a id="AURA_ASSERT_QUIT" href="#AURA_ASSERT_QUIT">`AURA_ASSERT_QUIT`</a>:
  Whether to quit the running application in case of assertion failures.
  - Values: valueless
  - Targets: all

- <a id="AURA_BENCHMARK" href="#AURA_BENCHMARK">`AURA_BENCHMARK`</a>:
  Enables benchmarking functionality that will measure the times of the audio callback (e.g. for calculating average values). See [`Time.hx`](https://github.com/MoritzBrueckner/aura/blob/master/Sources/aura/Time.hx). Use this feature with `Time.startBenchmark()`.
  - Values: valueless
  - Targets: all

- <a id="AURA_DEBUG" href="#AURA_DEBUG">`AURA_DEBUG`</a>:
  Enables debug functionality. See [`Debug.hx`](https://github.com/MoritzBrueckner/aura/blob/master/Sources/aura/utils/Debug.hx).
  - Values: valueless
  - Targets: all

- <a id="AURA_WITH_IRON" href="#AURA_WITH_IRON">`AURA_WITH_IRON`</a>:
  Enable support for Iron's vector types. This requires Iron to be available for the project. If you use Armory, there is no need to set this flag as Armory is automatically recognized by its `armory` flag.
  - Values: valueless
  - Targets: all
