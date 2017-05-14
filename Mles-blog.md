
## Mles - a way to distribute data efficiently

I have followed the path of Rust from early days with enthusiasm. As my own background is mostly C oriented, with emphasis on networking, I think I have a good insight all the problems C has, it indeed being "a quirky, flawed and enormous success" [1]. There is a tremendous effort of running additional tools to at least guarantee somewhat that large programs do what they are supposed to, if they are written with C. Selecting C-languange as a primary language to implement anything nowadays does not make sense, if we would have an option. Rust as a new safe and concurrent systems language is a very good option and with the zero-overhead combining C-programs and Rust-programs, even more so.

Is Rust then ready for solving networking problems and implementing new protocols? Instead of just pondering, I decided try is it able to do a new lightweight and distributed data service protocol which I named Mles (Modern Lightweight channEl Service). Without any worthy Rust experience, it would be a challenge that would really tell something about Rust networking.

The journey was not as easy and brief as I perhaps thought. It took more time than I anticipated initially, but it was certainly worth it! I ended up first writing synchronous version of the Mles server reference implementation. Serde with Serde CBOR crate provided a great framework to build on the first versions of the Mles protocol implementation. The synchronous implementation was a good training for Rust in general, recommended to anyone familiarizing Rust network programming. 

As my final goal was fully non-blocking and lock-free server implementation, I quite quickly started to reimplement the synchronous version with Rust asynchronous I/O crate Tokio. And there was some learning curve there, as Rust/Tokio has really cool features like closures, futures and tasks which I just had not bumped into in any other language earlier. 



## References

 1. The Development of the C Language, Dennis M. Ritchie