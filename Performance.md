How does FsPickler compare against other .Net serialization libraries in terms of performance? In this section we present a few microbenchmarks: we compared FsPickler against `BinaryFormatter`, `NetDataContractSerializer`, `Json.Net`, ServiceStack's `TypeSerializer` and `ProtoBuf-Net`. Code used to run the tests is available in the [FsPickler.PerfTests](https://github.com/nessos/FsPickler/tree/master/tests/FsPickler.PerfTests) project. Performance testing was done using the [PerfUtil](https://github.com/eiriktsarpalis/PerfUtil) library. Serializers that do not appear in charts failed to execute the roundtrip. Benchmarks are indicative and in no way scientific.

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

### Test 8: Array 3D (float, 200 x 200 x 200)

[[perf/array3D.png]]

### Test 9: F# Quotation

[[perf/quotation.png]]

### Test 10: Random object graph (n = 500, Pb = 20%)

[[perf/random.png]]
