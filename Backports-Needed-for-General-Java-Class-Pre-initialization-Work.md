* [JDK-8213713](https://bugs.openjdk.java.net/browse/JDK-8213713): Minor issues during MetaspaceShared::initialize_runtime_shared_and_meta_spaces. The issue appears to cause runtime overhead in some cases.
* [DK-8213587](https://bugs.openjdk.java.net/browse/JDK-8213587): Speed up CDS dump time by using resizable hashtables.
* [JDK-8206009](https://bugs.openjdk.java.net/browse/JDK-8206009): Move CDS java heap object archiving code to heapShared.hpp and heapShared.cpp.
* [JDK-8214756](https://bugs.openjdk.java.net/browse/JDK-8214756): SA should ignore archived java heap objects that are not in use.
* _[JDK-8218751](https://bugs.openjdk.java.net/browse/JDK-8218751): Do not store original classfiles inside the CDS archive._
* _[JDK-8221621](https://bugs.openjdk.java.net/browse/JDK-8221621): FindTests.gmk cannot handle "=" in TEST.groups comments._
* [JDK-8221351](https://bugs.openjdk.java.net/browse/JDK-8221351): Crash in KlassFactory::check_shared_class_file_load_hook.
* [JDK-8213898](https://bugs.openjdk.java.net/browse/JDK-8213898): CDS dumping of springboot asserts in G1ArchiveAllocator::alloc_new_region.
* [JDK-8214388](https://bugs.openjdk.java.net/browse/JDK-8214388): CDS dumping fails with java heap fragmentation.
* [JDK-8213563](https://bugs.openjdk.java.net/browse/JDK-8213563): appcds/sharedStrings/SharedStringsStress.java fails with 'GC triggered before VM initialization completed' error.
* _[JDK-8231895](https://bugs.openjdk.java.net/browse/JDK-8231895): Avoid String allocations in JVM_FindLoadedClass._

