Dyson4J consists of two primary feature sets... changing fan states and querying the fan's state and sensor data. These operations are performed asynchronously as to avoid blocking calls wherever possible. To do this, the [CompletableFuture](https://docs.oracle.com/en/java/javase/18/docs/api/java.base/java/util/concurrent/CompletableFuture.html) API is used extensively. If you want to learn more about CompletableFutures, [Baeldung has a great article on them](https://www.baeldung.com/java-completablefuture) and it is strongly advised to have at least a basic grasp on how they work.

Dyson4J is compiled against Java 17. You must be using Java 17 or newer in order to use this library.

# API Guides
- [Changing Fan States](https://github.com/2008Choco/Dyson4J/wiki/Changing-Fan-States)
- [Querying Fan States](https://github.com/2008Choco/Dyson4J/wiki/Querying-Fan-States)