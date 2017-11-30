To start debug your HOBBIT-related components (benchmarks and systems) locally you should check the following: 
1. Rabbitmq container is started 
1. Environment variables are specified 
1. BenchmarkController avoids execution of platform-specific methods in local mode (see the Notice)
1. Components (including avoided ones + LocalEvalStorage) are submitted to the SKD’s components executor

See [ExampleBenchmarkTest.java](https://github.com/hobbit-project/java-sdk/blob/master/src/test/java/com/agtinternational/hobbit/sdk/ExampleBenchmarkTest.java) as an example for the described operations. 

***Notice:*** debugging a BenchmarkController locally pay attention to avoid calling methods such as createDataGenerators(), createTaskGenerators(), createEvaluationStorage(), waitForDataGenToFinish(), waitForTaskGenToFinish(), waitForSystemToFinish() because these methods consider you to have a running instance of HOBBIT platform-controller and send/receive commands to it. Avoidance may be done via environment variable, which should be specified in your test/debugging code, but not in production-one. Please do not forget to include the avoided components to the debugging pipeline (just submit them into components executor). 
