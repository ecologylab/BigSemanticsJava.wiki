===Develop Java / C# Applications with BigSemantics===

You can also use BigSemantics in your Java or C# applications. The following of this section focuses on Java, but the process and paradigm applies to C# too.

You will need to [[Check out code and set up development environment | set up a development environment]].

To make it easy to use semantics in these applications, BigSemantics automatically generates native '''metadata classes''' in the target programming language, which have the same data structures as the metadata defined by wrappers, through the process of ''compiling''. At runtime, BigSemantics will map extracted semantics to instances of these metadata classes, and your program can operate on these instances the same way as it operates on native objects. See the tutorial on [[Tutorial on compiling wrappers | Compiling Wrappers]].

The BigSemantics runtime uses a callback mechanism to asynchronously return extracted metadata (as instances of metadata classes). You will need to first create a ''session'', and then request semantics with a callback method. See details in [[Use extracted metadata in program | Using BigSemantics in Program]].

With support from the underlying [https://github.com/ecologylab/simpl/wiki S.IM.PL.] framework, extracted semantics can be serialized, transferred across systems, and deserialized into native objects in another program. Special handling is needed to make sure that information can be transferred correctly. See the tutorial on [[Exchange semantic data across system boundaries | Exchanging semantics]].

We also included <a href="https://github.com/ecologylab/BigSemanticsJava/tree/master/BigSemanticsSDK/src/ecologylab/bigsemantics/example">code samples</a> in the BigSemantics source, for you to get started:

* [https://github.com/ecologylab/BigSemanticsJava/blob/master/BigSemanticsSDK/src/ecologylab/bigsemantics/example/ExampleOne.java The first example: basics]
* [[Code-samples#wiki-Weather_Data_Collector | Weather data collector]]
* [[Code-samples#wiki-Search_Multiple_Engines | Search multiple engines]]
* [[Code-samples#wiki-Linking_Semantics | Link semantic data from different web sites]]



Please refer to the [wiki for cross-platform BigSemantics] (https://github.com/ecologylab/BigSemantics/wiki) for support.
