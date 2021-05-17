Following is a list of CDS related backports needed for JDK 11 to lay out a more solid foundation for the general Java class pre-initialization work. Majority of the needed backports (CDS and heap archiving related) have already been landed in OpenJDK 11, thanks to the contributions by OpenJDK community. Those are are not listed here.

Bugs below in italic are not essential, but good to have (to avoid merge conflicts). The initial [prototype](http://cr.openjdk.java.net/~jiangli/Leyden/general_class_pre_initialization_core_mechanism/general_class_pre_init_patch_1) and additional changes & enhancements (to be open sourced) have been implemented on a codebase with all those included.

* [JDK-8213713](https://bugs.openjdk.java.net/browse/JDK-8213713): Minor issues during MetaspaceShared::initialize_runtime_shared_and_meta_spaces. The issue appears to cause runtime overhead in some cases.
* JDK-8205534 and JDK-8206309: Remove SymbolTable dependency from serviceability agent. Dependency for JDK-8210875.
* [JDK-8210875](https://bugs.openjdk.java.net/browse/JDK-8210875): Refactor CompactHashtable
* [JDK-8210388](https://bugs.openjdk.java.net/browse/JDK-8210388): Use hash table to store archived subgraph_info records.
* [JDK-8209971](https://bugs.openjdk.java.net/browse/JDK-8209971): TestOptionsWithRanges.java crashes in CDS mode with G1UpdateBufferSize=1.
* _[JDK-8210864](https://bugs.openjdk.java.net/browse/JDK-8210864): Reduce the use of metaspaceShared.hpp_
* [JDK-8206009](https://bugs.openjdk.java.net/browse/JDK-8206009): Move CDS java heap object archiving code to heapShared.hpp and heapShared.cpp.
* [DK-8213587](https://bugs.openjdk.java.net/browse/JDK-8213587): Speed up CDS dump time by using resizable hashtables.
* [JDK-8214756](https://bugs.openjdk.java.net/browse/JDK-8214756): SA should ignore archived java heap objects that are not in use.
* _[JDK-8218751](https://bugs.openjdk.java.net/browse/JDK-8218751): Do not store original classfiles inside the CDS archive._
* _[JDK-8221621](https://bugs.openjdk.java.net/browse/JDK-8221621): FindTests.gmk cannot handle "=" in TEST.groups comments._
* [JDK-8221351](https://bugs.openjdk.java.net/browse/JDK-8221351): Crash in KlassFactory::check_shared_class_file_load_hook.
* [JDK-8213898](https://bugs.openjdk.java.net/browse/JDK-8213898): CDS dumping of springboot asserts in G1ArchiveAllocator::alloc_new_region.
* [JDK-8214388](https://bugs.openjdk.java.net/browse/JDK-8214388): CDS dumping fails with java heap fragmentation.
* [JDK-8213563](https://bugs.openjdk.java.net/browse/JDK-8213563): appcds/sharedStrings/SharedStringsStress.java fails with 'GC triggered before VM initialization completed' error.
* _[JDK-8231895](https://bugs.openjdk.java.net/browse/JDK-8231895): Avoid String allocations in JVM_FindLoadedClass._

