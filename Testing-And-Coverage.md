# Testing and Coverage

 - [Introduction](#introduction)
 - [Running Tests](#running)
 - [Writing Tests](#writing)
   - [Helpers](#helpers)
 - [Code Coverage](#coverage)

<a name="introduction"/>

# Introduction

Cesil has an extensive test suite, using the [XUnit](https://xunit.net/) framework, in the [Cesil.Tests project](https://github.com/kevin-montrose/Cesil/tree/master/Cesil.Tests).  The test suite aims for complete coverage of all branches and configuration options, as well as error cases.

Cesil.Tests is built without nullable reference types (that is, it is 'null oblivious') to make testing appropriate detection of null errors simpler.

<a name="running"/>

# Running Tests

Tests can be run with any runner that understands [XUnit](https://xunit.net/) tests.  Two such runners are [Visual Studio's built-in runner](https://docs.microsoft.com/en-us/visualstudio/test/getting-started-with-unit-testing?view=vs-2019), and [`dotnet test`](https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-test?tabs=netcore21).

Certain cases are only explored in `DEBUG` builds, as they depend on instrumentation that is removed in `RELEASE` builds.

<a name="writing"/>

# Writing Tests

Cesil.Tests has a number of helpers that automate testing of certain functionality in conjunction with helpers in the Cesil project.  Any tests written should use the appropriate helpers to ensure that all special functionality is thoroughly tested.

Automated functionality tests cover:

 - Leaking [`IMemoryOwner<char>`](https://docs.microsoft.com/en-us/dotnet/api/system.buffers.memorypool-1?view=netcore-3.0)
 - Small buffer configurations
 - Fast-path short circuiting to avoid `await`s
 - Cancellation
 - Disposal
 
For ease of use, `using static Cesil.Tests.Helpers;` is declared in many test files.

<a name="helpers" />

## Helpers

There are eight helpers, one for each combination of "sync/async", "static/dynamic" and "read/write":

 - `Helpers.RunAsyncDynamicReaderVariants`
 - `Helpers.RunAsyncDynamicWriterVariants`
 - `Helpers.RunAsyncReaderVariants`
 - `Helpers.RunAsyncWriterVariants`
 - `Helpers.RunSyncWriterVariants`
 - `Helpers.RunSyncReaderVariants`
 - `Helpers.RunSyncDynamicReaderVariants`
 - `Helpers.RunSyncDynamicWriterVariants`

Every helper will check for leaks using an instrumented [`MemoryPool<char>`](https://docs.microsoft.com/en-us/dotnet/api/system.buffers.memorypool-1?view=netcore-3.0).

Every helper will run with a modified [[Options|Options]] that reduces certain buffers to their minimum size.

Every async helper will automate testing of different fast-path transition points.  This relies upon using `AsyncTestHelper.IsCompletedSuccessfully(...)` in Cesil code.

Every async helper will also automate testing that cancellation leaves the created reader/writer in a "poisoned" state.  It will also test that cancellation doesn't leave any resources undisposed.  This relies upon using `AwaitHelper.CheckCancellation(...)` and `AwaitHelper.ConfigureCancellableAwait(...)` in Cesil code.

The [`IDisposalTests.IDisposable`](https://github.com/kevin-montrose/Cesil/blob/23f69453393ddb1d7b41c032f13792815c9a5127/Cesil.Tests/DisposalTests.cs#L33) and [`IDisposalTests.IAsyncDisposable`](https://github.com/kevin-montrose/Cesil/blob/23f69453393ddb1d7b41c032f13792815c9a5127/Cesil.Tests/DisposalTests.cs#L1502) tests ensure that their respective interfaces are correctly implemented.  "Correctly implemented" means that double-disposal doesn't error and that all public members throw an [`ObjectDisposedException`](https://docs.microsoft.com/en-us/dotnet/api/system.objectdisposedexception?view=netcore-3.0) if accessed after being disposed.  These tests rely on types implementing `ITestableDisposable` and `ITestableAsyncDisposable` instead of directly implementing `IDisposable` and `IDisposableAsync`.

<a name="coverage" />

# Code Coverage

Cesil uses [`OpenCover`](https://github.com/OpenCover/opencover) to produce test coverage reports.  Unfortunately this only runs on Windows at the moment.

In order to produce a report, run `RunCodeCoverage.bat` in Cesil's root directory, this will place a report in the `TestCoverageResults` folder.

Cesil aims for complete coverage of all branches and lines, however certain edge cases prevent complete coverage from being achieved:

 - `await` hides a couple branches, often resulting in partial branch coverage (this appears as a yellow line in reports)
 - methods that never return can leave some trivial lines (typically a `}`) completely uncovered
   * you can avoid this in methods with non-void returns where you're calling a method on `Throw` by using a `return` statement

Any new functionality should have tests that fully cover it committed, subject to the above caveats.