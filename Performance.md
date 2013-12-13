How does FsPickler compare against other .Net serialization libraries in terms of performance? In this section we present a few benchmarks: we compared FsPickler against `BinaryFormatter`, `NetDataContractSerializer`, `Json.Net`, ServiceStack's `TypeSerializer` and `ProtoBuf.Net`. Code used to run the tests is available in the `FsPickler.Tests` project. Performance testing was done using the [PerfUtil](https://github.com/eiriktsarpalis/PerfUtil) library.

## Test 1: System.Tuple

