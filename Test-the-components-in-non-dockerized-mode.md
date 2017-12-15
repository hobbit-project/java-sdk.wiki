To start debug your HOBBIT-related components (benchmarks and systems) locally you should check the following: 
1. Rabbitmq container is started 
1. Environment variables are specified 
1. Benchmark and system are submitted components executor
1. * Internal components of the benchmark (dataGenerator, taskGenerator, evalStorage, evalModule) are submitted to StartStopContainersReaction.

* - the point should be checked only be benchmark designers

Benchmark components may be executed without any SDK-specific modifications. 

See [ExampleBenchmarkTest.java](https://github.com/hobbit-project/java-sdk/blob/master/src/test/java/com/agtinternational/hobbit/sdk/ExampleBenchmarkTest.java) as an example for the described operations. 