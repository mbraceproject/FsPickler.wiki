How does FsPickler compare against other .Net serialization libraries in terms of performance? In this section we present a few benchmarks: we compared FsPickler against `BinaryFormatter`, `NetDataContractSerializer`, `Json.Net`, ServiceStack's `TypeSerializer` and `ProtoBuf.Net`. Code used to run the tests is available in the `FsPickler.Tests` [project](https://github.com/eiriktsarpalis/FsPickler/tree/master/FsPickler.Tests). Performance testing was done using the [PerfUtil](https://github.com/eiriktsarpalis/PerfUtil) library. Serializers that do not appear in charts failed to perform the roundtrip test.

### Test 1: System.Tuple

[[perf/tuple.png]]

### Test 2: Array of Tuples

[[perf/tupleArray.png]]

### Test 3: Simple Record Class

[[perf/class.png]]

### Test 4: ISerializable Class

[[perf/iserializable.png]]

### Test 5: Generic Dictionary

[[perf/dictionary.png]]

### Test 6: Binary Tree

[[perf/binaryTree.png]]

### Test 7: F# list

[[perf/list.png]]

### Test 8: F# binary tree

[[perf/fsharpBinTree.png]]

### Test 9: F# Quotation

[[perf/quotation.png]]

### Test 10: Cyclic Object Graph

[[perf/cyclic.png]]
