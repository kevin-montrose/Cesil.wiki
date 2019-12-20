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

Cesil splits reading into two interfaces [`IReader<TRow>`](TODO) and [`IAsyncReader<TRow>`](TODO), for synchronous and asynchronous operations respectively.  The same conceptual operations are supported by each interface.

Reader interfaces are obtained with the `CreateReader(...)` and `CreateAsyncReader(...)` methods on [`IBoundConfiguration<TRow>`](TODO) instances.  Configurations are created with [`Configuration`](TODO) static class's `For<TRow>()` and `ForDynamic()` methods.

Particulars of the format being read, and the manner to initialize and mutate the created `TRow`, are controlled by the [[Options|Options]] \(and the [`ITypeDescriber`](TODO) on it) provided to create the [`IBoundConfiguration<TRow>`](TODO).  By default, [`Options.Default`](TODO) or [`Options.DynamicDefault`](TODO) are used - both of which use the [[Default Type Describer|Default Type Describer]].

Comments, assuming they are configured in the used [[Options|Options]], are skipped automatically by methods that do not explicitly return them.

<a name="synchronous" />

# Synchronous Reading

These methods all block if data is not available, and the underlying data stream has not completed.

If you know the underlying data stream will always return data and immediately complete (such as reading from a [`MemoryStream`](TODO) that has already been completely populated), this is the more efficient interface to use.

If your use case is entirely synchronous (ie. there's no other work your code could yield its thread to, you're calling [`ValueTask.Result`](TODO), etc.), then use the interface to avoid the inefficency of [sync-over-async](https://devblogs.microsoft.com/pfxteam/should-i-expose-synchronous-wrappers-for-asynchronous-methods/).

<a name="enumerateall" />

## `EnumerateAll()`

This method returns an [`IEnumerable<TRow>`](TODO) which can be used to create a [`IEnumerator<T>`](TODO), each call to [`MoveNext()`](TODO) only consuming as much data as is needed to return the next row.  Enumerating multiple times is not supported.

Typically, you will want to use this method with [`foreach`](TODO) or [LINQ](TODO) rather than consuming it directly.

<a name="readall" />

## `ReadAll()`

This method reads all rows into an [`List<TRow>`](TODO) and returns it.  This method does it's work eagerly, only returning once all rows have been read and the end of data has been reached.

This method is conceptually equivalent to calling [`ReadAll(new List<TRow>())`](#readallcollection)

<a name="readallcollection" />

## `ReadAll(TCollection)`

This methods reads all rows into a provided implementor of [`ICollection<TRow>`](TODO) and then returns that collection.  This method does it's work eagerly, only returning once all rows have been read and the end of data has been reached.

Modifying the provided collection while this method is running may result in undefined behavior.

<a name="tryread" />

## `TryRead(out TRow)`

This method attempts to read a single row, returning `true` if it does and `false` if it doesn't.  If it does read a row it is stored in the `out` parameter, otherwise `default(TRow)` is stored.

An instance of `TRow` is always obtained from the configured [`ITypeDescriber`](TODO) on each call.  To avoid creating excess rows, row instances can be reused with [`TryReadWithReuse(ref TRow)`](#tryreadreuse).

<a name="tryreadreuse" />

## `TryReadWithReuse(ref TRow)`

This method attempts to read a single row, returning `true` if it does and `false` if it doesn't.  If a row is read it will be stored into the value passed as a `ref` parameter if it is non-null, otherwise an instance of `TRow` will be obtained from the configured [`ITypeDescriber`](TODO).

This method returns `true` if a row is read, and `false` otherwise.  If `false` is returned, the value of the `ref` parameter should not be relied upon.

<a name="tryreadcomment" />

## `TryReadWithComment()`

This method attempts to read a row or a comment, returning a [`ReadWithCommentResult<TRow>`](TODO) representing the result.

An instance of `TRow` is always obtained from the configured [`ITypeDescriber`](TODO) on each call.  To avoid creating excess rows, row instances can be reused with [`TryReadWithCommentReuse(ref TRow)`](#tryreadcommentreuse).

<a name="tryreadcommentreuse" />

## `TryReadWithCommentReuse(ref TRow)`

This method attempts to read a row or a comment, returning a [`ReadWithCommentResult<TRow>`](TODO) representing the result.  If a row is read it will be stored into the value passed as a `ref` parameter if it is non-null, otherwise an instance of `TRow` will be obtained from the configured [`ITypeDescriber`](TODO).

<a name="asynchronous" />

# Asynchronous Reading

These methods do not block, if at any point data is not available they will yield control back to the calling thread and return a `ValueTask` or `ValueTask<TRow>`.  If it is possible to complete without yielding control, these methods will complete synchronously with only the minor overhead imposed by return `ValueTask`.

Every method takes an optional [`CancellationToken`](TODO), which is checked periodically to see if cancellation is requested.  Cancellation leaves the reader in an exceptional state, it is not legal to resume using a reader post-cancellation.

This is the preferred interface for most development scenarios, especially those (like web development) where blocking threads can lead to serious issues.  However, if your use case is naturally synchronous or you know that all data will be available without blocking then the [synchronous interface](#synchronous) is more efficient.

<a name="enumerateallasync" />

## `EnumerableAllAsync(CancellationToken)`

This method returns an [`IAsyncEnumerable<TRow>`](TODO) which can be used to create a [`IAsyncEnumerator<T>`](TODO), each call to [`MoveNextAsync()`](TODO) only consuming as much data as is needed to return the next row.  Enumerating multiple times is not supported.

Typically, you will want to use this method with [`async foreach`](TODO) rather than consuming it directly.

<a name="readallasync" />

## `ReadAllAsync(CancellationToken)`

This method reads all rows into an [`List<TRow>`](TODO), and returns a `ValueTask<List<TRow>>` wrapping it.  When the task completes, the list is fully populated.

This method is conceptually equivalent to calling [`ReadAllAsync(new List<TRow>(), CancellationToken)`](#readallcollectionasync)

<a name="readallcollectionasync" />

## `ReadAllAsync(TCollection, CancellationToken)`

This methods reads all rows into a provided implementor of [`ICollection<TRow>`](TODO), and returns a `ValueTask<TCollection>` wrapping it.  When the task completes, the list is fully populated.

Modifying the provided collection while the return task has not yet completed may result in undefined behavior.

<a name="tryreadasync" />

## `TryReadAsync(CancellationToken)`

This method attempts to read a single row, returning a `ValueTask<ReadResult<TRow>>` representing the result.

An instance of `TRow` is always obtained from the configured [`ITypeDescriber`](TODO) on each call.  To avoid creating excess rows, row instances can be reused with [`TryReadWithReuseAsync(ref TRow, CancellationToken)`](#tryreadreuseasync).

<a name="tryreadreuseasync" />

## `TryReadWithReuseAsync(ref TRow, CancellationToken)`

This method attempts to read a single row, returning a `ValueTask<ReadResult<TRow>>` representing the result.  If a row is read it will be stored into the value passed as a `ref` parameter if it is non-null, otherwise an instance of `TRow` will be obtained from the configured [`ITypeDescriber`](TODO).

Modifying or re-using the instance, if any, the `ref` parameter was pointing to while the task has not yet completed may result in undefined behavior.

<a name="tryreadcommentasync" />

## `TryReadWithCommentAsync(CancellationToken)`

This method attempts to read a row or a comment, returning a [`ValueTask<ReadWithCommentResult<TRow>>`](TODO) representing the result.

An instance of `TRow` is always obtained from the configured [`ITypeDescriber`](TODO) on each call.  To avoid creating excess rows, row instances can be reused with [`TryReadWithCommentReuseAsync(ref TRow, CancellationToken)`](#tryreadcommentreuse).

<a name="tryreadcommentreuseasync" />

## `TryReadWithCommentReuseAsync(ref TRow, CancellationToken)`

This method attempts to read a row or a comment, returning a [`ValueTask<ReadWithCommentResult<TRow>>`](TODO) representing the result.  If a row is read it will be stored into the value passed as a `ref` parameter if it is non-null, otherwise an instance of `TRow` will be obtained from the configured [`ITypeDescriber`](TODO).

Modifying or re-using the instance, if any, the `ref` parameter was pointing to while the task has not yet completed may result in undefined behavior.

<a name="disposing" />

# Disposing

Reading can block, or return tasks that do not complete in the asynchronous case, until the underlying data stream completes - and accordingly readers take conceptual ownership of the underlying data stream.  This means that calling [`Dispose()`](TODO) (on `IReader<TRow>`) or [`DisposeAsync()`](TODO) (on `IAsyncReader<TRow>`) will invoke the equvialent method on the underlying data stream.

If `TRow` is bound to `dynamic`, disposing _may_ result in all returned rows also being disposed - this behavior is controlled by the used [[Options|Options#dynamic-disposal]].

Typically, disposing will be handled with either `using` or `await using` statements rather than direct calls to the appropiate methods.

<a name="threadsafety" />

# Thread Safety

No methods exposed by any reader are thread safe, invoking any of them simultaneous may result in undefined behavior.  That said, it is legal to _change_ the thread invoking methods provided there is no overlap in invocation.

As all async methods return a `ValueTask` or `ValueTask<TRow>`, [it is illegal to `await` or invoke `AsTask()` on their returns multiple times](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask-1?view=netcore-3.0#remarks).