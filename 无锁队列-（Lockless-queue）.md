在框架中我封装了一个无锁队列，主要是用来处理一些多线程的业务，但需要注意的是，该队列，在同一时刻只能有一个线程读，和同一个线程写，如果同时有多个线程写或者读，那就需要加锁，在`XSFLog`中，写日志时便加了锁。

In the framework I encapsulated a lockless queue, mainly used to deal with some multi-threaded business, but it should be noted that the queue, at the same time can only have one thread to read, and only one thread to write, if there are multiple threads to write or read, it needs to lock, in `XSFLog`, write logs will add a lock.

这部分代码是从之前做端游的时候保留下来的，属于比较轻量的实现。

This part of the code is retained from previous PC games and is a relatively lightweight implementation.

* Assets\XSF\XSFQueue.cs