Here are some recommendations for making performant, lightweight plugins.

### Better Coding

* Seize the day with lombok. It will speed up your coding by a large margin!
* Package privacy is absolutely fine. A lot of projects use too many packages. Often having 10 classes in the same package is more maintainable.
* Comments if you're programming something complicated.

### Performance

* Asynchronous IO / networking – the less the main thread has to do, the better. See Concurrency Tips.
  * Sync IO is OK at startup. Preferably load data files async to speed up server start. Loading config files sync is fine.
* Avoid PlayerMoveEvent at all costs – it fires way too often
* Prefer a repeating task per player than a repeating task which iterates through all online players.
* No auto-updaters, metrics, or similar. They're just annoying.
* Skript is good for front-end and fast deployment. But using it for backend is discouraged.

### Concurrency Tips

* No need to make little things async – thread creation is costly too.
* **Thread-proof everything** you use in a concurrent program.
* CompletableFuture is the future. It will make your life a lot easier.
* ProtocolLib's PacketAdapter also has an async option. Use it.
* When working with flatfiles, the default ForkJoinPool from CompletableFuture is fine.
* When you need MySQL, HikariCP is very effective. Ideally, use a fixed connection pool and a fixed thread pool of the same size. Surprisingly, a smaller connection pool is often better!
* Since concurrency can be tricky, all the more comments are encouraged

## Style Guide

There is no official style guide. The objective is faster, better coding – not a rigourous code of rules you have to abide by.

If you do have a lot of keywords on a field, consider [keyword ordering](https://stackoverflow.com/questions/10299067/modifier-keyword-order-in-java). But it's not a big deal really.