
## Mles - a way to distribute data efficiently

jq-rs, 14.5.2017

I have followed the path of Rust from early days with enthusiasm. As my own background is mostly C-language oriented, with emphasis on networking, I think I have some insight to all the problems C has, it indeed being "a quirky, flawed and enormous success" [1]. There is a tremendous effort of running additional tools to at least somewhat guarantee that large programs do what they are supposed to, if they are written with C. Selecting C-languange as a primary language to implement almost anything nowadays does not make sense, if we would have an option. And we have: Rust as a safe and concurrent systems language is a very good such option, solving most of the C-problems at compile time. And with the zero-overhead combining C-programs and Rust-programs, even more so.

Is Rust then ready for solving networking problems and implementing new protocols? Instead of just pondering, I decided try is it able to do a new lightweight and distributed publish/subscribe data service protocol which I named Mles (Modern Lightweight channEl Service). Without any worthy earlier Rust experience, it would be a challenge that would really tell something about Rust networking support.

The journey took more time than I anticipated initially, but it was certainly worth it! All implementation was done on my free time (usually when it was raining (which was often, to be honest)). I ended up first writing synchronous version of the Mles server reference implementation. Serde with Serde CBOR crate provided a great framework to build on the first versions of the Mles protocol implementation. The synchronous implementation was a good training for Rust in general, recommended to anyone familiarizing Rust network programming. 

As my final goal was fully non-blocking and lock-free server implementation, I quite quickly started to re-implement the synchronous version with Rust asynchronous I/O crate Tokio. And there was some learning curve there, as Rust/Tokio has really cool features like closures, futures and tasks which I just had not bumped into in any other language earlier. If you know e.g. Haskell, many Rust features might be quite familiar to you.

Today, I think I am close to 1.0.0 release of Mles reference implementation and Mles protocol at same time. All relevant features are implemented and additional WebSocket proxy support was added in the last days, which will make the implementation maybe more relevant to users which have already WebSocket clients available. I'll publish alpha-release in the near weeks/months, if nothing major comes up. Feel free to try them and give feedback! You can find more info at http://mles.io

I really enjoyed the journey and Rust will be my number one choice in the future to almost any task. During the journey, the absolutely great thing was the Rust community! I was not alone learning and solving the problems encountered. Thanks to all that helped, e.g. on the IRC and Gitter channels. The Rust Book [2] is awesome! The answers to StackOverflow and Reddit are also just wonderful and complete for Rust, grand stuff. Special thanks in no particular order to @pyfisch, @carllerche and @tanriol, you made the difference, I really appreciate it!

## References

 1. The Development of the C Language, Dennis M. Ritchie, http://heim.ifi.uio.no/inf2270/programmer/historien-om-C.pdf
 2. The Rust Programming Language, https://doc.rust-lang.org/book/