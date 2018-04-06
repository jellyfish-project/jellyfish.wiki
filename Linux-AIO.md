## Why Linux AIO?

Seastar blog says, 

> In the storage world, the situation is different. Applications use synchronous I/O and many threads to allow concurrent operation, or else the use mmap and hope that they don’t need to block. But if your disk supports hundreds of thousands of I/O operations per second (IOPS), as many modern SSDs do, this approach is not viable.

## How Rust supports Linux AIO?

[tokio-linux-aio](https://github.com/hmwill/tokio-linux-aio) supports Linux AIO via syscall (not libaio).

## 参考資料

* [Qualifying Filesystems for Seastar and ScyllaDB](https://www.scylladb.com/2016/02/09/qualifying-filesystems/) - XFS seems nice! and seastar currently no more uses libaio, use syscall directly.
* [バッファキャッシュとAIO（1）](https://www.oreilly.co.jp/community/blog/2010/08/buffer-cache-and-aio-part1.html)
* [バッファキャッシュとAIO（2）](https://www.oreilly.co.jp/community/blog/2010/09/buffer-cache-and-aio-part2.html)
* [バッファキャッシュとAIO（3）](https://www.oreilly.co.jp/community/blog/2010/09/buffer-cache-and-aio-part3.html)
* [バッファキャッシュとAIO（4）](https://www.oreilly.co.jp/community/blog/2010/08/buffer-cache-and-aio-part4.html)