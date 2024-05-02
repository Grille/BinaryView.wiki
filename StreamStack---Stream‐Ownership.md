## StreamStack / Stream-Ownership
Stack of [Streams](https://learn.microsoft.com/de-de/dotnet/api/system.io.stream)<br>
On Dispose all streams are popped in order, and these the StreamStack takes ownership of are disposed.

## StreamStackUser
Base class for BinaryViewWriter, BinaryViewReader and BinaryView

Contains a StreamStack instance, and some other components that are shared between these classes.

## Stream Ownership

Generally, if you give a stream into a StreamStack or one of the types that use it, it will not take ownership, unless the `leaveOpen` argument is explicitly set to false.
