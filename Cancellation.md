# Cancellation

 - [Introduction](#introduction)
 - [Remarks](#remarks)

<a name="introduction" />

# Introduction

Cesil methods that return a [`ValueTask`](TODO) or [`ValueTask<T>`](TODO) commonly take a [`CancellationToken`](TODO) in order to support requesting the cancellation of an async task.  For more details, refer to [Cancellation in Managed Threads](https://docs.microsoft.com/en-us/dotnet/standard/threading/cancellation-in-managed-threads).

<a name="remarks" />

# Remarks

Cesil makes no guarantees about how often a [`CancellationToken`](TODO) will be consulted to determine if cancellation has been requested.  That said, an attempt is made to check in at "reasonable" points - such as after a row is read/written or after an asynchronously continuation resumes.

Underlying `async` code that Cesil sits on top of (for example, a `TextReader` during async reading) will receive the [`CancellationToken`](TODO) that is provided (or [`CancellationToken.None`](TODO) if no token is provided).  Cesil cannot make guarantees about how, and how often, such code uses the provided [`CancellationToken.None`](TODO).

If cancellation is requested, the Cesil interface (a [`IReader<TRow>`](TODO), [`IAsyncReader<TRow>`](TODO), [`IWriter<TRow>`](TODO), [`IAsyncWriter<TRow>`](TODO)) will be "poisoned" as if any other exception was raised and cannot be used post-cancellation.  Additionally, Cesil makes no guarantees that any read or write operations in flight won't leave the underlying stream in an odd state - with a value partially written, or data read but not processed for example.