###Attention -- Distributed Servers
---------------------------------------

[Ehcache](http://ehcache.org), the default cache implementation used by Play2.0, does not work on distributed application servers.

If you have distributed servers, use the [Memcached Plugin](https://github.com/mumoshu/play2-memcached) or something similar.