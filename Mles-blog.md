
## Mles - a way to distribute data efficiently

14.5.2017

I have followed the path of Rust from early days with enthusiasm. As my own background is mostly C oriented, with emphasis on networking, I think I have a good insight all the problems C has, it indeed being "a quirky, flawed and enormous success" [1]. There is a tremendous effort of running additional tools to at least guarantee somewhat that large programs do what they are supposed to, if they are written with C. Selecting C-languange as a primary language to implement almost anything nowadays does not make sense, if we would have an option. Rust as a new safe and concurrent systems language is a very good option, solves really most C problems and with the zero-overhead combining C-programs and Rust-programs, even more so.

Is Rust then ready for solving networking problems and implementing new protocols? Instead of just pondering, I decided try is it able to do a new lightweight and distributed publish/subscribe data service protocol which I named Mles (Modern Lightweight channEl Service). Without any worthy earlier Rust experience, it would be a challenge that would really tell something about Rust networking.

The journey was not as easy and brief as I perhaps thought. It took more time than I anticipated initially, but it was certainly worth it! I ended up first writing synchronous version of the Mles server reference implementation. Serde with Serde CBOR crate provided a great framework to build on the first versions of the Mles protocol implementation. The synchronous implementation was a good training for Rust in general, recommended to anyone familiarizing Rust network programming. 

As my final goal was fully non-blocking and lock-free server implementation, I quite quickly started to re-implement the synchronous version with Rust asynchronous I/O crate Tokio. And there was some learning curve there, as Rust/Tokio has really cool features like closures, futures and tasks which I just had not bumped into in any other language earlier. 

Today I think I am close to a 1.0 release of Mles reference implementation and Mles protocol. All relevant features are implemented and additional WebSocket proxy support was added in the last days, which will make the implementation maybe more relevant to users which have already WebSocket clients available. I'll publish alpha-release in the near weeks/months, if nothing major comes up. Feel free to try them and give feedback! You can find more info at http://mles.io

I really enjoyed the journey and Rust will be my number one choice in the future to almost any task. During the journey, the absolutely great thing was the Rust community! Thanks to all that helped, in the IRC and Gitter channels. The answers to Stackoverflow and Reddit are just wonderful and complete for Rust. Special thanks in no particular order to @pyfisch, @carllerche and @tanriol, you made the difference, I really appreciate it!

## References

 1. The Development of the C Language, Dennis M. Ritchie