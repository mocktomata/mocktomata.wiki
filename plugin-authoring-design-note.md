When writing plugin, I want to:

- able to run tests in different platforms
- able to get a clear message that without the plugin it will not work.
- able to test if the plugin is needed in different platforms

To achieve these, I need the following:

- A cli command to create a plugin repository with the necessary config and structure to run tests in different platforms.
  - defaulting to use `jest` and make the tests similar to those in `komondor`.
- Able to create test harness that allows the test to add the new plugin along with the plugins loaded per platform.
- Able to run tests in trio
  - `komondorTest.trio()` is useful during development, but cannot be saved to source control because the `live` and `save` run will call the actual external dependency.
  - `komondorTest` test mode can be altered by environment variable `KOMONDOR_TEST_MODE=simulate` so it will do the simulate run only during CI.
- saved spec can be purged.
  - add timestamp globally using environment variable and then purge any not touched saved spec.
  - plan for post `7.0`
- each platform has their own saved spec
  - may share across platform based on the set of plugins loaded
  - plan for post `7.0` or `8.0`
