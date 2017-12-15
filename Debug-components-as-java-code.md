The SDK allows you to execute your HOBBIT-related in non-dockerized mode (as java code). 
Benchmark components do not require any SDK-specific modifications.

See the components of the [DummyBenchmark](https://github.com/hobbit-project/java-sdk/tree/master/src/main/java/org/hobbit/sdk/examples/dummybenchmark) and the [ExampleBenchmarkTest.java](https://github.com/hobbit-project/java-sdk/blob/16e05191430941007db6f7343301e4804a868d42/src/test/java/org/hobbit/sdk/ExampleBenchmarkTest.java#L148) to start local execution/debug process. 

Here is the brief description of pipeline implemented in the ExampleBenchmarkTest.java: 
1. Rabbitmq container [is started](https://github.com/hobbit-project/java-sdk/blob/16e05191430941007db6f7343301e4804a868d42/src/test/java/org/hobbit/sdk/ExampleBenchmarkTest.java#L54)
1. Environment variables [are specified](https://github.com/hobbit-project/java-sdk/blob/16e05191430941007db6f7343301e4804a868d42/src/test/java/org/hobbit/sdk/ExampleBenchmarkTest.java#L59) 
1. Benchmark and system [are submitted](https://github.com/hobbit-project/java-sdk/blob/16e05191430941007db6f7343301e4804a868d42/src/test/java/org/hobbit/sdk/ExampleBenchmarkTest.java#L117) to components executor
1. Internal components of the benchmark (dataGenerator, taskGenerator, evalStorage, evalModule) [are submitted](https://github.com/hobbit-project/java-sdk/blob/16e05191430941007db6f7343301e4804a868d42/src/test/java/org/hobbit/sdk/ExampleBenchmarkTest.java#L89) to StartStopContainersReaction (in case if source codes of the benchmark are debugging). 

Once you have finished with non-dockerized debugging, then it is time to proceed to [docker images creation and debugging them in dockerized mode](https://github.com/hobbit-project/java-sdk/wiki/Test-the-components-in-dockerized-mode). 