<p align="center"><img src="docs/banner.jpg" width="100%" alt="NanoKernel, starts from 512 bytes, has Snake. An old low-poly computer in a dark room with a green snake crawling out of its screen. Work in progress."></p>

When an old PC turns on, it reads the first 512 bytes off the disk and does whatever they say. It doesn't check who wrote them, so we wrote them.

Ours load the rest of NanoKernel, and then you get a command line, a few tools and two games. There's no Windows or Linux underneath. It's all x86 assembly.

> [!NOTE]
> NanoKernel is a work in progress. It boots and works, but there's plenty we still want it to run. Yes, we know about Doom.

![The NanoKernel command line](docs/shell.png)

## Try it

Download `nanokernel.img` from the [latest release](https://github.com/LabsAmpersand/NanoKernel/releases/latest), install [QEMU](https://www.qemu.org/) (a computer inside your computer), and run:

```sh
qemu-system-i386 -drive file=nanokernel.img,format=raw,if=floppy
```

Type `help` and go from there.

## What you can type

| Command | What it does |
|---|---|
| `help` | lists the commands |
| `echo <text>` | says it back to you |
| `clear` or `cls` | clears the screen |
| `color <0-15>` | changes the text colour |
| `sysinfo` | shows the processor, memory and boot drive |
| `mem` | shows the full memory map |
| `snake` | plays Snake |
| `guess` | guess a number from 1 to 100 |
| `about` | says who made it |
| `reboot` | starts again |
| `shutdown` | turns it off (in QEMU) |

![Snake running on NanoKernel](docs/snake.png)

## Build it yourself

You need [NASM](https://www.nasm.us/) and QEMU.

```sh
make        # or ./build.sh, makes build/nanokernel.img
make run    # starts it in QEMU
```

## How it works

| File | What it is |
|---|---|
| `boot/stage1.asm` | the 512 bytes that load everything else |
| `kernel/stage2.asm` | the command line, tools and games |
| `legacy/boot_shell.asm` | where it started: a whole shell in one 512-byte sector |

It stays in 16-bit real mode, writes straight to the screen's memory, and asks the BIOS for the keyboard, disk and memory size.

Everything it prints also goes out of the serial port, and you can type through it too, which makes it easy to script:

```sh
qemu-system-i386 -drive file=build/nanokernel.img,format=raw,if=floppy \
                 -display none -serial tcp:127.0.0.1:4455,server,nowait
```

Then connect to `127.0.0.1:4455` and type commands.

## License

[MIT](LICENSE). Made by [Ampersand Labs](https://github.com/LabsAmpersand).

What should it run next? Tell us on [Instagram](https://www.instagram.com/mpersandlabs/).
