This fork of Ghidra improves analysis of RISCV-64 code, especially code dealing with network functions.  The base version of Ghidra does a pretty good job with fully linked RISCV-64 user-space programs.  It is less good with user-space and kernel driver or load module infrastructure where a lot of the networking decisions are made.

RISCV-64 implementations promise good power-per-Hz performance, with reasonably tight core sizes and easy instruction set additions.  That should make the technology attractive in high performance network appliances appearing in 2026 and thereafter.

Network code is infamous for generating race conditions.  Is Ghidra up to the task of inspecting concurrent RISCV-64 network code?  As an example, if a compiler generated the wrong type of `fence` instruction within a network driver like `igc.ko`, would we be able to find that error?

We'll assume network appliances are built on something like the [SiFive P550](https://www.sifive.com/boards/hifive-pro-p550) development board, perhaps with four or more 10 GbE network interfaces and two or more RISCV sockets.  If we need a concrete network challenge, we'll assume two or more of those network interfaces are configured for link aggregation with eBPF and XDP taking a major role in seamless integration of the inbound packet streams.

Other assumed context:

* The `master` branch should track Ghidra's home master branch.
* The `riscv_relocations` branch absorbs and extends https://github.com/NationalSecurityAgency/ghidra/pull/3816.
  * The offered code makes no provision for anything but a 64 bit Little Endian RISCV design.
  * as of 5 August 2023 the handler for `R_RISCV_GOT_HI20` is incorrect.  This relocation occurs in PIC object files which do not actually
    contain a GOT section.  Perhaps a reference to shared zero-initialized storage?
* The RISCV-toolchain is https://github.com/riscv/riscv-gnu-toolchain or something similar, with gcc-12 or better.
* The base OS for the network appliance is Ubuntu or Fedora, with a 6.3+ Linux kernel
