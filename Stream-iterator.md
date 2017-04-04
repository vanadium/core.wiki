> This is work-in-progress.

There are many ways to do iteration in Go.  Rather than leaving it to each developer to make the decision, this document specifies one solution for the case when it is difficult or impossible to know the number of objects that the iterator will return (the records in a file, streaming RPCs).  To fetch an element, you will likely have to make a blocking call.

Note that because Go does not support generics, this document defines conventions rather than defining Go interfaces.

Example client:

```
s := provider.Stream()
for s.Advance() {
  val := s.Value()
  …
  if enough {
    s.Cancel()
    // Optional, s.Advance() would subsequently return false.
    break
  }
}

if s.Err() != nil && s.Err() != verror.ErrCanceled {
  return s.Err()
}
```

API:

```
type <DataProvider> interface {
  // Stream provides a way to iterate over the values in
  // <DataProvider>.
  Stream() Stream
}

type Stream interface {
  // Advance stages an element so the client can retrieve it
  // with Value.  Advance returns true iff an element has been
  // staged.  The client must call Advance before calling Value.
  // The client must call Cancel if it does not iterate through 
  // all elements (i.e. until Advance returns false).  Advance 
  // may block if an element is not immediately available.
  Advance() bool

  // Value returns the element that was staged by Advance.
  // Value always returns this staged value until the next
  // call to Advance.  Value may panic if Advance returned
  // false or was not called at all.  Value does not block.
  //
  // In general, the behavior of Value is undefined if the 
  // underlying collection of elements changes while iteration is 
  // in progress.  If <DataProvider> supports concurrent 
  // modification, it should document its behavior.

  Value() <DataProviderType>
  // Err returns a non-nil error iff the stream encountered
  // any errors.  Err does not block.  Err should be called
  // after Advance returns false (i.e. after the for-loop
  // terminates).  Err returns verror.ErrCanceled if the iterator
  // was canceled.
  Err() error

  // Cancel notifies the stream provider that it can stop
  // producing elements.  The client should call Cancel if
  // it does not iterate through all elements (i.e. until Advance
  // returns false).  Cancel is idempotent and can be called
  // concurrently with a goroutine that is iterating via
  // Advance/Value.  Cancel causes Advance to subsequently
  // return  false, but it does not interfere with the currently
  // staged value.  Cancel causes Err to return
  // verror.ErrCanceled if there was not already an error.
  // Cancel does not block.
  Cancel()
}
```

## Alternatives

### Channels

### Closures

### Multiple return values

### Java-style iterators

### HasValue/Value

# References

[A Survey of Iterator (or Generator) Patterns in golang](https://ewencp.org/blog/golang-iterators/)