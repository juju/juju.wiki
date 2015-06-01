If you're writing a worker -- and almost everything that juju does happens inside a worker -- you should be aware of the following guidelines. They're not necessarily comprehensive, and not *necessarily* to be followed without question; but if you're not following the advice on this page, you should have a very good reason and have talked it through with fwereade.

  * If you really just want to run a dumb function on its own goroutine, use `worker.NewSimpleWorker`.

  * If you just want to do something every \<period\>, use `worker.NewPeriodicWorker`.

  * If you want to react to watcher events, you should probably use `worker.NewNotifyWorker or worker.NewStringsWorker`.

  * If your worker has any methods outside the `worker.Worker` interface, DO NOT use any of the above callback-style workers. Those methods, that need to communicate with the main goroutine, *need* to know that goroutine's state, so that they don't just hang forever.

  * To restate the previous point: basically *never* do a naked channel send/receive. If you're building a structure that makes you think you need them, you're most likely building the wrong structure.

  * If you're writing a custom worker, and not using a `tomb.Tomb`, you are almost certainly doing it wrong. Read the [blog post](http://blog.labix.org/2011/10/09/death-of-goroutines-under-control), or just the [code](http://launchpad.net/tomb) -- it's less than 200 lines and it's about 50% comments.

  * If you're letting `tomb.ErrDying` leak out of your workers to any clients, you are definitely doing it wrong -- you risk stopping another worker with that same error, which will quite rightly panic (because that tomb is *not* yet dying).

  * If it's possible for your worker to call `.tomb.Done()` more than once, or less than once, you are *definitely* doing it very very wrong indeed.

  * If you're using `.tomb.Dead()`, you are very probably doing it wrong -- the only reason (that I'm aware of) to select on that `.Dead()` rather than on `.Dying()` is to leak inappropriate information to your clients. They don't care if you're dying or dead; they care only that the component is no longer functioning reliably and cannot fulfil their requests. Full stop. Whatever started the component needs to know why it failed, but that parent is usually not the same entity as the client that's calling methods.

  * If you're using `worker/singular`, you are quite likely to be doing it wrong, because you've written a worker that breaks when distributed. Things like provisioner and firewaller only work that way because we weren't smart enough to write them better; but you should generally be writing workers that collaborate correctly with themselves, and eschewing the temptation to depend on the funky layer-breaking of singular.

  * If you're passing a \*state.State into your worker, you are almost certainly doing it wrong. The layers go worker->apiserver->state, and any attempt to skip past the apiserver layer should be viewed with *extreme* suspicion.

  * Don't try to make a worker into a singleton (this isn't particularly related to workers, really, singleton is enough of an antipattern on its own). Singletons are basically the same as global variables, except even worse, and if you try to make them responsible for goroutines they become more horrible still.