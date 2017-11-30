Then your HOBBIT-related components (benchmarks and systems) pass the [non-dockerized tests](https://github.com/hobbit-project/java-sdk/wiki/Test-the-components-in-non-dockerized-mode) you may start to debug them in dockerized mode. When all your components show an expected behavior in dockerized mode, images may be uploaded to the online platform. 

Before debugging your components please check the following:
1. Dockerizer builders for your components are implemented
1. Dockerizers of components are submitted to the SKD’s components executor

See [ExampleBenchmarkTest.java](https://github.com/hobbit-project/java-sdk/blob/master/src/test/java/com/agtinternational/hobbit/sdk/ExampleBenchmarkTest.java) as an example for the described operations. 

_**Notice:**_ Whenthe SDK builds images from specified docker builders it uses the compiled jar-files from the directory (target by default) as it was specified in template (see BuildBasedDockersBuilder.java). Make sure, that jars are packaged (mvn package) and contain actual code including all the required dependencies (“fat” jars). For packaging “fat” jars please use the shade plugin.
 
_**Notice:**_ When containers in your pipeline start to show an expected behavior you may skip their recreation (incl. image rebuilding) to save time. Add “useCachedContainer()” to builders of the particular components to be skipped. Be careful to update cached containers after any changes in their builders else the changes will not be applied to cached containers.

# Design dockerBuilders for your components

To run your components inside docker containers you should configure dockerizers for them. Dockerizers are responsible for building/pulling images, creation/deletion/starting/stopping of containers and getting logs from them.
Dockerizers are configured via builders, two types of builders are presented in the SDK: 
1. Generic ones: HobbitDockersBuilder, BuildBasedDockersBuilder, PullBasedDockersBuilder
1. Specific ones: ExampleDockersBuilder, BenchmarkDockerBuilder, SystemAdaptherDockerBuilder, etc…

Specific builders extend the generic ones and are actual only for the ExampleBenchmark included into SDK. You may use them as a basis for your components with some changes (at least WorkDir, jarFilePath, RepoPath). All the specific builders in the example share the same 

Implementing builders please pay attention to the following:
1. Template for dynamic DockerFiles creation is specified correctly. (May be shared for multiple components, see BuildBasedDockersBuilder and ExampleDockersBuilder)
1. Environment variables and runner classes  for builders are declared properly (depend on particular components)
