# Writing

 - [Introduction](#introduction)
 - [Synchronous Writing](#synchronous)
   - [`Write(TRow)`](#write)
   - [`WriteAll(IEnumerable<TRow>)`](#writeall)
   - [`WriteComment(string)`](#writecomment)
   - [`WriteComment(ReadOnlySpan<char>)`](#writecomment-span)
 - [Asynchronous Writing](#asynchronous)
   - [`WriteAsync(TRow, CancellationToken)`](#writeasync)
   - [`WriteAllAsync(IEnumerable<TRow>, CancellationToken)`](#writeallasync)
   - [`WriteAllAsync(IAsyncEnumerable<TRow>, CancellationToken)`](#writeallasyncasync)
   - [`WriteCommentAsync(string, CancellationToken)`](#writecommentasync)
   - [`WriteCommentAsync(ReadOnlyMemory<char>, CancellationToken)`](#writecommentasync-memory)
 - [Disposing](#disposing)
 - [Thread Safety](#threadsafety)

<a name="introduction" />

# Introduction

Cesil splits writing into two interfaces [`IWriter<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IWriter-1.html) and [`IAsyncWriter<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IAsyncWriter-1.html), for synchronous and asynchronous operations respectively.  The same conceptual operations are supported by each interface.

Writer interfaces are obtained with the `CreateWriter(...)` and `CreateAsyncWriter(...)` methods on [`IBoundConfiguration<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IBoundConfiguration-1.html) instances.  Configurations are created with the [`Configuration`](https://kevin-montrose.github.io/Cesil/api/Cesil.Configuration.html) static class's [`For<TRow>()`](https://kevin-montrose.github.io/Cesil/api/Cesil.Configuration.html#Cesil_Configuration_For__1) and [`ForDynamic()`](https://kevin-montrose.github.io/Cesil/api/Cesil.Configuration.html#Cesil_Configuration_For__1_Cesil_Options_) methods.

Particulars of the format being read, and the manner to initialize and mutate the created `TRow`, are controlled by the [[Options|Options]] \(and the [`ITypeDescriber`](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html) on it) provided to create the [`IBoundConfiguration<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IBoundConfiguration-1.html).  By default, [`Options.Default`](https://kevin-montrose.github.io/Cesil/api/Cesil.Options.html#Cesil_Options_Default) or [`Options.DynamicDefault`](https://kevin-montrose.github.io/Cesil/api/Cesil.Options.html#Cesil_Options_DynamicDefault) are used - both of which use the [[Default Type Describer|Default Type Describer]].

Comments can only be written if they are supported by the used [[Options|Options]].

<a name="synchronous" />

# Synchronous Writing

These methods may block if writing to the underlying data stream blocks.  Blocking is influenced by the [[Options|Options]] used, but in general you should assume these methods block.

If you know the underlying data stream will never block when written to, this is the more efficient interface to use.

If your use case is entirely synchronous (ie. there's no other work your code could yield its thread to, you're calling [`ValueTask<T>.Result`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask-1.result?view=netcore-3.0), etc.), then use the interface to avoid the inefficency of [sync-over-async](https://devblogs.microsoft.com/pfxteam/should-i-expose-synchronous-wrappers-for-asynchronous-methods/).

<a name="write" />

## `Write(TRow)`

This method writes a single row.

After this method returns, mutating the provided row will not affect serialization.

Data may not be written to the underlying stream when this method returns, as pending data may be buffered across calls.  Write buffering can be influenced by the [[Options|Options#write-buffer-hint]] used.

<a name="writeall" />

## `WriteAll(IEnumerable<TRow>)`

This method fully enumerates the given [`IEnumerable<TRow>`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=netcore-3.0), writing each row in order.  This method returns the number of rows written.

After this method returns, mutating the provided rows or [`IEnumerable<TRow>`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=netcore-3.0) will not affect serialization.

Data may not be written to the underlying stream when this method returns, as pending data may be buffered across calls.  Write buffering can be influenced by the [[Options|Options#write-buffer-hint]] used.

<a name="writecomment" />

## `WriteComment(string)`

This method writes a comment, if the [[Options|Options#comment-char]] used supports it.

If comments are not supported, this method will throw an exception.

If a comment contains the row ending sequence in [[Options|Options#row-ending]] the comment will be split into multiple comments lines.

Data may not be written to the underlying stream when this method returns, as pending data may be buffered across calls.  Write buffering can be influenced by the [[Options|Options#write-buffer-hint]] used.

<a name="writecomment-span" />

## `WriteComment(ReadOnlySpan<char>)`

This method writes a comment, if the [[Options|Options#comment-char]] used supports it.

If comments are not supported, this method will throw an exception.

If a comment contains the row ending sequence in [[Options|Options#row-ending]] the comment will be split into multiple comments lines.

Data may not be written to the underlying stream when this method returns, as pending data may be buffered across calls.  Write buffering can be influenced by the [[Options|Options#write-buffer-hint]] used.

<a name="asynchronous" />

# Asynchronous Writing

These methods do not block, if at any point the underlying data stream is not able to complete immediately the methods will yield control back to the calling thread and return a [`ValueTask`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask?view=netcore-3.0) or [`ValueTask<TRow>`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask-1?view=netcore-3.0).

Every method takes an optional [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken?view=netcore-3.0), which is checked periodically to see if cancellation is requested.  Cancellation leaves the writer in an exceptional state, it is not legal to resume using a writer post-cancellation.

If you know the underlying data stream will never block when written to, the [synchronous interface](#synchronous) is more efficient.

This is the preferred interface for most development scenarios, especially those (like web development) where blocking threads can lead to serious issues.  However, if your use case is naturally synchronous or you know that all data can be written without blocking then the [synchronous interface](#synchronous) is more efficient.

<a name="writeasync" />

## `WriteAsync(TRow, CancellationToken)`

This method writes a single row.

Mutating the given row prior to the returned [`ValueTask`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask?view=netcore-3.0) completing may result in undefined behavior.

Data may not be written to the underlying stream when the returned [`ValueTask`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask?view=netcore-3.0) completes, as pending data may be buffered across calls.  Write buffering can be influenced by the [[Options|Options#write-buffer-hint]] used.

<a name="writeallasync" />

## `WriteAllAsync(IEnumerable<TRow>, CancellationToken)`

This method fully enumerates the given [`IEnumerable<TRow>`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=netcore-3.0), writing each row in order.  This method returns the number of rows written.

Mutating the [`IEnumerable<TRow>`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=netcore-3.0) or the `TRow` instances it enumerates prior to the returned [`ValueTask`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask?view=netcore-3.0) completing may result in undefined behavior.

This method differs from [`WriteAllAsync(IAsyncEnumerable<TRow>, CancellationToken)`](#writeallasyncasync) by assuming that enumerating rows will not block.  If a call to [`MoveNext()`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerator.movenext?view=netcore-3.0) blocks, this method may also block.

Data may not be written to the underlying stream when the returned [`ValueTask`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask?view=netcore-3.0) completes, as pending data may be buffered across calls.  Write buffering can be influenced by the [[Options|Options#write-buffer-hint]] used.

<a name="writeallasyncasync" />

## `WriteAllAsync(IAsyncEnumerable<TRow>, CancellationToken)`

This method fully enumerates the given [`IAsyncEnumerable<TRow>`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.iasyncenumerable-1?view=netcore-3.0), writing each row in order.  This method returns the number of rows written.

Mutating the [`IAsyncEnumerable<TRow>`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.iasyncenumerable-1?view=netcore-3.0) or the `TRow` instances it enumerates prior to the returned [`ValueTask`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask?view=netcore-3.0) completing may result in undefined behavior.

This method differs from [`WriteAllAsync(IEnumerable<TRow>, CancellationToken)`](#writeallasync) by supporting the case where an enumeration might itself require asynchronous work to complete.  This makes it possible to avoid blocking in cases where I/O or significant computation is needed to implement an enumerable.

Data may not be written to the underlying stream when the returned [`ValueTask`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask?view=netcore-3.0) completes, as pending data may be buffered across calls.  Write buffering can be influenced by the [[Options|Options#write-buffer-hint]] used.

<a name="writecommentasync" />

## `WriteCommentAsync(string, CancellationToken)`

This method writes a comment, if the [[Options|Options#comment-char]] used supports it.

If comments are not supported, this method will throw an exception.

If a comment contains the row ending sequence in [[Options|Options#row-ending]] the comment will be split into multiple comments lines.

Data may not be written to the underlying stream when the returned [`ValueTask`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask?view=netcore-3.0) completes, as pending data may be buffered across calls.  Write buffering can be influenced by the [[Options|Options#write-buffer-hint]] used.

<a name="writecommentasync-memory" />

## `WriteCommentAsync(ReadOnlyMemory<char>, CancellationToken)`

This method writes a comment, if the [[Options|Options#comment-char]] used supports it.

If comments are not supported, this method will throw an exception.

If a comment contains the row ending sequence in [[Options|Options#row-ending]] the comment will be split into multiple comments lines.

Data may not be written to the underlying stream when the returned [`ValueTask`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask?view=netcore-3.0) completes, as pending data may be buffered across calls.  Write buffering can be influenced by the [[Options|Options#write-buffer-hint]] used.

<a name="disposing" />

# Disposing

Writing takes conceptual ownership of the underlying data stream for symmetry with [[reading|Reading]].  This means that calling [`Dispose()`](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable.dispose?view=netcore-3.0) (on `IWriter<TRow>`) or [`DisposeAsync()`](https://docs.microsoft.com/en-us/dotnet/api/system.iasyncdisposable.disposeasync?view=netcore-3.0) (on `IAsyncWriter<TRow>`) will invoke the equvialent method on the underlying data stream.

Flushing any buffered writes may be deferred until a writer is disposed - failing to dispose a writer may result in data not being written.

Typically, disposing will be handled with either `using` or `await using` statements rather than direct calls to the appropriate methods.

<a name="threadsafety" />

# Thread Safety

No methods exposed by any writer are thread safe, invoking any of them simultaneous may result in undefined behavior.  That said, it is legal to _change_ the thread invoking methods provided there is no overlap in invocation.

As all async methods return a [`ValueTask`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask?view=netcore-3.0) or [`ValueTask<TRow>`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask-1?view=netcore-3.0), [it is illegal to `await` or invoke `AsTask()` on their returns multiple times](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask-1?view=netcore-3.0#remarks).