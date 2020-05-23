# Reading

 - [Introduction](#introduction)
 - [Synchronous Reading](#synchronous)
   - [`EnumerateAll()`](#enumerateall)
   - [`ReadAll()`](#readall)
   - [`ReadAll(TCollection)`](#readallcollection)
   - [`TryRead(out TRow)`](#tryread)
   - [`TryReadWithReuse(ref TRow)`](#tryreadreuse)
   - [`TryReadWithComment()`](#tryreadcomment)
   - [`TryReadWithCommentReuse(ref TRow)`](#tryreadcommentreuse)
 - [Asynchronous Reading](#asynchronous)
   - [`EnumerateAllAsync(CancellationToken)`](#enumerateallasync)
   - [`ReadAllAsync(CancellationToken)`](#readallasync)
   - [`ReadAllAsync(TCollection, CancellationToken)`](#readallcollectionasync)
   - [`TryReadAsync(CancellationToken)`](#tryreadasync)
   - [`TryReadWithReuseAsync(ref TRow, CancellationToken)`](#tryreadreuseasync)
   - [`TryReadWithCommentAsync(CancellationToken)`](#tryreadcommentasync)
   - [`TryReadWithCommentReuseAsync(ref TRow, CancellationToken)`](#tryreadcommentreuseasync)
 - [Disposing](#disposing)
 - [Thread Safety](#threadsafety)

<a name="introduction" />

# Introduction

Cesil splits reading into two interfaces [`IReader<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IReader-1.html) and [`IAsyncReader<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IAsyncReader-1.html), for synchronous and asynchronous operations respectively.  The same conceptual operations are supported by each interface.

Reader interfaces are obtained with the `CreateReader(...)` and `CreateAsyncReader(...)` methods on [`IBoundConfiguration<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IBoundConfiguration-1.html) instances.  Configurations are created with the [`Configuration`](https://kevin-montrose.github.io/Cesil/api/Cesil.Configuration.html) static class's `For<TRow>()` and `ForDynamic()` methods.

Particulars of the format being read, and the manner to initialize and mutate the created `TRow`, are controlled by the [[Options|Options]] \(and the [`ITypeDescriber`](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html) on it) provided to create the [`IBoundConfiguration<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IBoundConfiguration-1.html).  By default, [`Options.Default`](https://kevin-montrose.github.io/Cesil/api/Cesil.Options.html#Cesil_Options_Default) or [`Options.DynamicDefault`](https://kevin-montrose.github.io/Cesil/api/Cesil.Options.html#Cesil_Options_DynamicDefault) are used - both of which use the [[Default Type Describer|Default Type Describer]].

Comments, assuming they are configured in the used [[Options|Options]], are skipped automatically by methods that do not explicitly return them.

<a name="synchronous" />

# Synchronous Reading

These methods all block if data is not available, and the underlying data stream has not completed.

If you know the underlying data stream will always return data and immediately complete (such as reading from a [`MemoryStream`](https://docs.microsoft.com/en-us/dotnet/api/system.io.memorystream?view=netcore-3.0) that has already been completely populated), this is the more efficient interface to use.

If your use case is entirely synchronous (ie. there's no other work your code could yield its thread to, you're calling [`ValueTask<T>.Result`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask-1.result?view=netcore-3.0), etc.), then use this interface to avoid the inefficiency of [sync-over-async](https://devblogs.microsoft.com/pfxteam/should-i-expose-synchronous-wrappers-for-asynchronous-methods/).

<a name="enumerateall" />

## `EnumerateAll()`

This method returns an [`IEnumerable<TRow>`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=netcore-3.0) which can be used to create an [`IEnumerator<T>`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerator-1?view=netcore-3.0), each call to [`MoveNext()`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerator.movenext?view=netcore-3.0#System_Collections_IEnumerator_MoveNext) only consuming as much data as is needed to return the next row.  Enumerating multiple times is not supported.

Typically, you will want to use this method with [`foreach`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/foreach-in) or [LINQ](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/) rather than consuming it directly.

<a name="readall" />

## `ReadAll()`

This method reads all rows into a [`List<TRow>`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=netcore-3.0) and returns it.  This method does it's work eagerly, only returning once all rows have been read and the end of data has been reached.

This method is conceptually equivalent to calling [`ReadAll(new List<TRow>())`](#readallcollection)

<a name="readallcollection" />

## `ReadAll(TCollection)`

This methods reads all rows into a provided implementation of [`ICollection<TRow>`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.icollection-1?view=netcore-3.0) and then returns that collection.  This method does it's work eagerly, only returning once all rows have been read and the end of data has been reached.

Modifying the provided collection while this method is running may result in undefined behavior.

<a name="tryread" />

## `TryRead(out TRow)`

This method attempts to read a single row, returning `true` if it does and `false` if it doesn't.  If it does read a row it is stored in the `out` parameter, otherwise `default(TRow)` is stored.

An instance of `TRow` is always obtained from the configured [`ITypeDescriber`](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html) on each call.  To avoid creating excess rows, row instances can be reused with [`TryReadWithReuse(ref TRow)`](#tryreadreuse).

<a name="tryreadreuse" />

## `TryReadWithReuse(ref TRow)`

This method attempts to read a single row, returning `true` if it does and `false` if it doesn't.  If a row is read it will be stored into the value passed as a `ref` parameter if it is non-null, otherwise an instance of `TRow` will be obtained from the configured [`ITypeDescriber`](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html).

This method returns `true` if a row is read, and `false` otherwise.  If `false` is returned, the value of the `ref` parameter should not be relied upon.

<a name="tryreadcomment" />

## `TryReadWithComment()`

This method attempts to read a row or a comment, returning a [`ReadWithCommentResult<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.ReadWithCommentResult-1.html) representing the result.

An instance of `TRow` is always obtained from the configured [`ITypeDescriber`](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html) on each call.  To avoid creating excess rows, row instances can be reused with [`TryReadWithCommentReuse(ref TRow)`](#tryreadcommentreuse).

<a name="tryreadcommentreuse" />

## `TryReadWithCommentReuse(ref TRow)`

This method attempts to read a row or a comment, returning a [`ReadWithCommentResult<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.ReadWithCommentResult-1.html) representing the result.  If a row is read it will be stored into the value passed as a `ref` parameter if it is non-null, otherwise an instance of `TRow` will be obtained from the configured [`ITypeDescriber`](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html).

<a name="asynchronous" />

# Asynchronous Reading

These methods do not block, if at any point data is not available they will yield control back to the calling thread and return a [`ValueTask`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask?view=netcore-3.0) or [`ValueTask<TRow>`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask-1?view=netcore-3.0).  If it is possible to complete without yielding control, these methods will complete synchronously with only the minor overhead imposed by return [`ValueTask`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask?view=netcore-3.0).

Every method takes an optional [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken?view=netcore-3.0), which is checked periodically to see if cancellation is requested.  Cancellation leaves the reader in an exceptional state, it is not legal to resume using a reader post-cancellation.

This is the preferred interface for most development scenarios, especially those (like web development) where blocking threads can lead to serious issues.  However, if your use case is naturally synchronous or you know that all data will be available without blocking then the [synchronous interface](#synchronous) is more efficient.

<a name="enumerateallasync" />

## `EnumerateAllAsync(CancellationToken)`

This method returns an [`IAsyncEnumerable<TRow>`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.iasyncenumerable-1?view=netcore-3.0) which can be used to create a [`IAsyncEnumerator<T>`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.iasyncenumerator-1?view=netcore-3.0), each call to [`MoveNextAsync()`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.iasyncenumerator-1.movenextasync?view=netcore-3.0#System_Collections_Generic_IAsyncEnumerator_1_MoveNextAsync) only consuming as much data as is needed to return the next row.  Enumerating multiple times is not supported.

Typically, you will want to use this method with [`await foreach`](https://docs.microsoft.com/en-us/dotnet/csharp/tutorials/generate-consume-asynchronous-stream#async-streams-provide-a-better-way) rather than consuming it directly.

<a name="readallasync" />

## `ReadAllAsync(CancellationToken)`

This method reads all rows into a [`List<TRow>`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=netcore-3.0), and returns a [`ValueTask<List<TRow>>`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask-1?view=netcore-3.0) wrapping it.  When the task completes, the list is fully populated.

This method is conceptually equivalent to calling [`ReadAllAsync(new List<TRow>(), CancellationToken)`](#readallcollectionasync)

<a name="readallcollectionasync" />

## `ReadAllAsync(TCollection, CancellationToken)`

This methods reads all rows into a provided implementation of [`ICollection<TRow>`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.icollection-1?view=netcore-3.0), and returns a [`ValueTask<TCollection>`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask-1?view=netcore-3.0) wrapping it.  When the task completes, the list is fully populated.

Modifying the provided collection while the returned task has not yet completed may result in undefined behavior.

<a name="tryreadasync" />

## `TryReadAsync(CancellationToken)`

This method attempts to read a single row, returning a [`ValueTask<ReadResult<TRow>>`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask-1?view=netcore-3.0) representing the result.

An instance of `TRow` is always obtained from the configured [`ITypeDescriber`](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html) on each call.  To avoid creating excess rows, row instances can be reused with [`TryReadWithReuseAsync(ref TRow, CancellationToken)`](#tryreadreuseasync).

<a name="tryreadreuseasync" />

## `TryReadWithReuseAsync(ref TRow, CancellationToken)`

This method attempts to read a single row, returning a [`ValueTask<ReadResult<TRow>>`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask-1?view=netcore-3.0) representing the result.  If a row is read it will be stored into the value passed as a `ref` parameter if it is non-null, otherwise an instance of `TRow` will be obtained from the configured [`ITypeDescriber`](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html).

Modifying or re-using the instance, if any, the `ref` parameter was pointing to while the task has not yet completed may result in undefined behavior.

<a name="tryreadcommentasync" />

## `TryReadWithCommentAsync(CancellationToken)`

This method attempts to read a row or a comment, returning a [`ValueTask<ReadWithCommentResult<TRow>>`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask-1?view=netcore-3.0) representing the result.

An instance of `TRow` is always obtained from the configured [`ITypeDescriber`](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html) on each call.  To avoid creating excess rows, row instances can be reused with [`TryReadWithCommentReuseAsync(ref TRow, CancellationToken)`](#tryreadcommentreuse).

<a name="tryreadcommentreuseasync" />

## `TryReadWithCommentReuseAsync(ref TRow, CancellationToken)`

This method attempts to read a row or a comment, returning a [`ValueTask<ReadWithCommentResult<TRow>>`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask-1?view=netcore-3.0) representing the result.  If a row is read it will be stored into the value passed as a `ref` parameter if it is non-null, otherwise an instance of `TRow` will be obtained from the configured [`ITypeDescriber`](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html).

Modifying or re-using the instance, if any, the `ref` parameter was pointing to while the task has not yet completed may result in undefined behavior.

<a name="disposing" />

# Disposing

Reading can block, or return tasks that do not complete in the asynchronous case, until the underlying data stream completes - and accordingly readers take conceptual ownership of the underlying data stream.  This means that calling [`Dispose()`](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable.dispose?view=netcore-3.0#System_IDisposable_Dispose) (on [`IReader<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IReader-1.html)) or [`DisposeAsync()`](https://docs.microsoft.com/en-us/dotnet/api/system.iasyncdisposable.disposeasync?view=netcore-3.0#System_IAsyncDisposable_DisposeAsync) (on [`IAsyncReader<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IAsyncReader-1.html)) will invoke the equivalent method on the underlying data stream.

If `TRow` is bound to `dynamic`, disposing _may_ result in all returned rows also being disposed - this behavior is controlled by the used [[Options|Options#dynamic-disposal]].

Typically, disposing will be handled with either `using` or `await using` statements rather than direct calls to the appropriate methods.

<a name="threadsafety" />

# Thread Safety

No methods exposed by any reader are thread safe, invoking any of them simultaneous may result in undefined behavior.  That said, it is legal to _change_ the thread invoking methods provided there is no overlap in invocation.

As all async methods return a [`ValueTask`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask?view=netcore-3.0) or [`ValueTask<TRow>`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask-1?view=netcore-3.0), [it is illegal to `await` or invoke `AsTask()` on their returns multiple times](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask-1?view=netcore-3.0#remarks).