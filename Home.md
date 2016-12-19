Welcome to the libuvcpp wiki!
=============================

Introduction
------------
libuv c++ wrapper library.


HOW TO
------
Basic sequence for calling APIs is as follows.

1. Open a context by calling UvContext::open(). Context must be always opened before all APis.
2. Initialize a handle object calling init() you want to use(for example, UvTcp::init() )
3. Call APIs for your logic.
4. Run event loop. ( call UvContext::run() or call uv_run() directly )
5. Before terminating a process, call UvContext::close()

UvContext
----------
* Opening a context
Context must be always opened before all APis. 
To open UvContext or create, call UvContext::open().
> UvContext can be created only one instance per thread.
Internally, context is stored in thread local storage.

* Run with already existing event loopo
To run with existing loop, specify loop when calling UvContext::open()
for example, UvContext::open(uv_default_loop())

Samples
-------
* Refer to samples folder in source
	- chatsvr : simple chating server
	- chatclient : simple chating client

API
---
* UvTimer
* UvPrepare
* UvCheck
* UvIdle
* UvAsync
* UvPoll
* UvTcp
* UvPipe
* UvTty
* UvUdp
* UvFsEvent
* UvFsPoll
