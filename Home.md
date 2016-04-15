## Cortex-M4 Hello World wiki!

Here are some notes on running the Cortex-M4 bare metal rust demo from https://github.com/antoinealb/rust-demo-cortex-m]



1. Download a nightly [build](https://www.rust-lang.org/downloads.html)
    * (Used 1.10 nightly build commit-has: 2b6020723115e77ebe94f228c0c9b977b9199c6e commit-data: 2016-04-13)
1. Install ```gcc-arm-none-eabi``` package from https://launchpad.net/~terry.guo/+archive/ubuntu/gcc-arm-embedded
2. From zinc download ```thumbv7m-none-eabi.json``` and delete the ```“data-type” ...``` line (See [this](https://github.com/rust-lang/rust/pull/32375) for more info)
3. Build lib core according to the blog post http://antoinealb.net/programming/2015/05/01/rust-on-arm-microcontroller.html
    *Run ```rustc -C opt-level=2 -Z no-landing-pads --target thumbv7m-none-eabi -g rust/src/libcore/lib.rs --out-dir libcore-thumbv7m```
4. Created and build the `runtime.rs` file as defined in the blog post after commenting outhe line ```“#[lang="stack_exhausted"] extern fn stack_exhausted() {}”```
5. Checkout the repo https://github.com/antoinealb/rust-demo-cortex-m
6. cp the core directory (```libcore-thumbv7m```), the ```rust``` directory used to build ```libcore``` and target files we just build (``` runtime.o```, ```runtime.rs```, ```thumbv7m-none-eabi``` to the repo root
7. Init the ```tivaware``` and ```lm4flash``` submodule but I accidentally checked out the head of the rust repo so make sure you are still using the correct commit.
8. Follow the build instructions on the repo
    * ```make libs```, ```make```
9. Make sure you have libusb-1-0-0-dev installed
10. Run ```make lm4tools``` from the ```lm4tools``` directory
11. Run ```sudo ./lm4flash ../../main.bin```