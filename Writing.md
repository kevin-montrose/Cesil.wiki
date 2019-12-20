# Writing

 - [Introduction](#introduction)
 - [Synchronous Writing](#synchronous)
   - [`Write(TRow)`](#write)
   - [`WriteAll(IEnumerable<TRow>)`](#writeall)
   - [`WriteComment(string)`](#writecomment)
 - [Asynchronous Writing](#asynchronous)
   - [`WriteAsync(TRow, CancellationToken)`](#writeasync)
   - [`WriteAllAsync(IEnumerable<TRow>, CancellationToken)`](#writeallasync)
   - [`WriteAllAsync(IAsyncEnumerable<TRow>, CancellationToken)`](#writeallasyncasync)
   - [`WriteCommentAsync(string, CancellationToken)`](#writecommentasync)
 - [Disposing](#disposing)
 - [Thread Safety](#threadsafety)

<a name="introduction" />

# Introduction

Cesil splits writing into two interfaces [`IWriter<TRow>`](TODO) and [`IAsyncWriter<TRow>`](TODO), for synchronous and asynchronous operations respectively.  The same conceptual operations are supported by each interface.

Writer interfaces are obtained with the `CreateWriter(...)` and `CreateAsyncWriter(...)` methods on [`IBoundConfiguration<TRow>`](TODO) instances.  Configurations are created with [`Configuration`](TODO) static class's `For<TRow>()` and `ForDynamic()` methods.

Particulars of the format being read, and the manner to initialize and mutate the created `TRow`, are controlled by the [[Options|Options]] \(and the [`ITypeDescriber`](TODO) on it) provided to create the [`IBoundConfiguration<TRow>`](TODO).  By default, [`Options.Default`](TODO) or [`Options.DynamicDefault`](TODO) are used - both of which use the [[Default Type Describer|Default Type Describer]].

Comments can only be written if they are supported by the used [[Options|Options]].

<a name="synchronous" />

# Synchronous Writing

These methods may block if writing to the underlying data stream blocks.  Blocking is influenced by the [[Options|Options]] used, but in general you should assume these methods block.

If you know the underlying data stream will never block when written to, this is the more efficient interface to use.

If your use case is entirely synchronous (ie. there's no other work your code could yield its thread to, you're calling [`ValueTask.Result`](TODO), etc.), then use the interface to avoid the inefficency of [sync-over-async](https://devblogs.microsoft.com/pfxteam/should-i-expose-synchronous-wrappers-for-asynchronous-methods/).

<a name="write" />

## `Write(TRow)`

This method writes a single row.

After this method returns, mutating the provided row will not affect serialization.

Data may not be written to the underlying stream when this method returns, as pending data may be buffered across calls.  Write buffering can be influenced by the [[Options|Options#write-buffer-hint]] used.

<a name="writeall" />

## `WriteAll(IEnumerable<TRow>)`

This method fully enumerates the given [`IEnumerable<TRow>`](TODO), writing each row in order..

After this method returns, mutating the provided rows or [`IEnumerable<TRow>`](TODO) will not affect serialization.

Data may not be written to the underlying stream when this method returns, as pending data may be buffered across calls.  Write buffering can be influenced by the [[Options|Options#write-buffer-hint]] used.

<a name="writecomment" />

## `WriteComment(string)`

This method writes a comment, if the [[Options|Options#comment-char]] used supports it.

If comments are not supported, this method will throw and exception.

If a comment contains the row ending sequence in [[Options|Options#row-ending]] the comment will be split into multiple comments lines.

Data may not be written to the underlying stream when this method returns, as pending data may be buffered across calls.  Write buffering can be influenced by the [[Options|Options#write-buffer-hint]] used.

<a name="asynchronous" />

# Asynchronous Writing

These methods do not block, if at any point the underlying data stream is not able to complete immediately the methods will yield control back to the calling thread and return a `ValueTask` or `ValueTask<TRow>`.

Every method takes an optional [`CancellationToken`](TODO), which is checked periodically to see if cancellation is requested.  Cancellation leaves the writer in an exceptional state, it is not legal to resume using a writer post-cancellation.

If you know the underlying data stream will never block when written to, this is the more efficient interface to use.

This is the preferred interface for most development scenarios, especially those (like web development) where blocking threads can lead to serious issues.  However, if your use case is naturally synchronous or you know that all data can be written without blocking then the [synchronous interface](#synchronous) is more efficient.

<a name="writeasync" />

## `WriteAsync(TRow, CancellationToken)`

This method writes a single row.

Mutating the given row prior to the returned [`ValueTask`](TODO) completing may result in undefined behavior.

Data may not be written to the underlying stream when the returned [`ValueTask`](TODO) completes, as pending data may be buffered across calls.  Write buffering can be influenced by the [[Options|Options#write-buffer-hint]] used.

<a name="writeallasync" />

## `WriteAllAsync(IEnumerable<TRow>, CancellationToken)`

This method fully enumerates the given [`IEnumerable<TRow>`](TODO), writing each row in order.

Mutating the [`IEnumerable<TRow>`](TODO) or the `TRow` instances it enumerates prior to the returned [`ValueTask`](TODO) completing may result in undefined behavior.

This method differs from [`WriteAllAsync(IAsyncEnumerable<TRow>, CancellationToken)`](#writeallasyncasync) by assuming that enumerating rows will not block.  If a call to [`MoveNext()`](TODO) blocks, this method may also block.

Data may not be written to the underlying stream when the returned [`ValueTask`](TODO) completes, as pending data may be buffered across calls.  Write buffering can be influenced by the [[Options|Options#write-buffer-hint]] used.

<a name="writeallasyncasync" />

## `WriteAllAsync(IAsyncEnumerable<TRow>, CancellationToken)`

This method fully enumerates the given [`IAsyncEnumerable<TRow>`](TODO), writing each row in order.

Mutating the [`IAsyncEnumerable<TRow>`](TODO) or the `TRow` instances it enumerates prior to the returned [`ValueTask`](TODO) completing may result in undefined behavior.

This method differs from [`WriteAllAsync(IEnumerable<TRow>, CancellationToken)`](#writeallasync) by supporting the case where an enumeration might itself require asynchronous work to complete.  This makes it possible to avoid blocking in cases where I/O or significant computation is needed to implement an enumerable.

Data may not be written to the underlying stream when the returned [`ValueTask`](TODO) completes, as pending data may be buffered across calls.  Write buffering can be influenced by the [[Options|Options#write-buffer-hint]] used.

<a name="writecomment" />

## `WriteCommentAsync(string, CancellationToken)`

This method writes a comment, if the [[Options|Options#comment-char]] used supports it.

If comments are not supported, this method will throw and exception.

If a comment contains the row ending sequence in [[Options|Options#row-ending]] the comment will be split into multiple comments lines.

Data may not be written to the underlying stream when the returned [`ValueTask`](TODO) completes, as pending data may be buffered across calls.  Write buffering can be influenced by the [[Options|Options#write-buffer-hint]] used.

<a name="disposing" />

# Disposing

Writing takes conceptual ownership of the underlying data stream for symmetry with [[reading|Reading]].  This means that calling [`Dispose()`](TODO) (on `IReader<TRow>`) or [`DisposeAsync()`](TODO) (on `IAsyncReader<TRow>`) will invoke the equvialent method on the underlying data stream.

Flushing any buffered writes may be defered until a writer is disposed - failing to dispose a writer may result in data not being written.

Typically, disposing will be handled with either `using` or `await using` statements rather than direct calls to the appropiate methods.

<a name="threadsafety" />

# Thread Safety

No methods exposed by any writer are thread safe, invoking any of them simultaneous may result in undefined behavior.  That said, it is legal to _change_ the thread invoking methods provided there is no overlap in invocation.

As all async methods return a `ValueTask` or `ValueTask<TRow>`, [it is illegal to `await` or invoke `AsTask()` on their returns multiple times](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask-1?view=netcore-3.0#remarks).