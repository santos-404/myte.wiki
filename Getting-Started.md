# Getting Started with Myte

Until stable versions are available, you can download and build Myte from source.

## Cloning the Repository

To get the source code:

```bash
git clone https://github.com/santos-404/myte.git
cd myte
```

## Building the Project

You can build the Myte binary using Go:

```bash
go build -o myte
```

This command compiles the source and produces an executable named `myte`.

## Running the REPL

Once built, you can launch the Myte REPL by running:

```bash
./myte
```

If you prefer, you can move the binary to a directory included in your `PATH` so you can run `myte` from anywhere. Otherwise, running `./myte` from the build directory is sufficient.

The REPL provides an interactive environment for experimenting with the language.

---

More updates will follow as the language matures and stable versions become available.