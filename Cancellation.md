# Cancellation

 - [Introduction](#introduction)
 - [Remarks](#remarks)

<a name="introduction" />

# Introduction

Cesil methods that return a [`ValueTask`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask?view=netcore-3.0) or [`ValueTask<T>`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask-1?view=netcore-3.0) commonly take a [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken?view=netcore-3.0) in order to support requesting the cancellation of an async task.  For more details, refer to [Cancellation in Managed Threads](https://docs.microsoft.com/en-us/dotnet/standard/threading/cancellation-in-managed-threads).

<a name="remarks" />

# Remarks

Cesil makes no guarantees about how often a [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken?view=netcore-3.0) will be consulted to determine if cancellation has been requested.  That said, an attempt is made to check in at "reasonable" points - such as after a row is read/written or after an asynchronously continuation resumes.

Underlying `async` code that Cesil sits on top of (for example, a `TextReader` during async reading) will receive the [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken?view=netcore-3.0) that is provided (or [`CancellationToken.None`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken.none?view=netcore-3.0) if no token is provided).  Cesil cannot make guarantees about how, and how often, such code uses the provided [`CancellationToken.None`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken.none?view=netcore-3.0).

If cancellation is requested, the Cesil interface (a [`IReader<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IReader-1.html), [`IAsyncReader<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IAsyncReader-1.html), [`IWriter<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IWriter-1.html), [`IAsyncWriter<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IAsyncWriter-1.html)) will be "poisoned" as if any other exception was raised and cannot be used post-cancellation.  Additionally, Cesil makes no guarantees that any read or write operations in flight won't leave the underlying stream in an odd state - with a value partially written, or data read but not processed for example.