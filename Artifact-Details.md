# Installed Software

The artifact VM has two significant directories:

- `~/Desktop/stopify-artifact/` contains Stopify's source code, an automated
  benchmark harness, and precompiled, pre-Stopified benchmarks to reproduce the
  evaluation section of the accepted version of the paper.

- `~/Desktop/pyret-artifact/` contains a modified prototype of the Pyret
  language's compiler, bootstrapped using Stopify. Both the output of this
  compiler *and the compiler itself* are instrumented using Stopify to be
  pausable in a Web page. This directory includes a server to locally demo this
  Pyret+Stopify prototype in a Web programming environment.

The VM was Chrome 64 and Firefox 58 installed and everything needed to build Stopify from scratch.

## Modifying Benchmarks or adding new benchmarks

The `./stopify-artifact/stopify/stopify/benchmarks/` directory contains:

1. All the original source programs (i.e., in 10 languages),

2. The JS generated using 10 X-to-JS compilers, and

3. The stopified JS needed for benchmarking.

If you make a change to Stopify, you will want to clear the database and regenerate the stopified JS. To do so,
please follow the directions in the
[README](https://github.com/plasma-umass/stopify-aec#stopify-benchmarks) for
the benchmarks repository.

If you want to add a new benchmark, you will need to install an X-to-JS compiler yourself. The VM is not pre-configured with each compiler. However, each language directory has a Makefile that should work once a compiler is installed.

## Running the Experiments in Microsoft Edge and Safari

If you have access to either of these browsers on the host machine, you can
attach to the Stopify benchmark server by opening a port from the host to the
VM. With `benchmark-server.sh` running in the VM, visit the VirtualBox
settings for the Stopify artifact at *Settings > Network > Advanced > Port
Forwarding*. Add a rule forwarding host port 8080 to guest port 4997.

With port forwarding set up properly between the host and guest, navigate to
`localhost:8080` in Safari or Microsoft Edge on the host machine.

## Pyret demo

The artifact contains Pyret's online IDE built using Stopify. The IDE
internally uses Stopify's stack saving mechanism instead of Pyret's own
mechanism.

### Running
The VM contains a bootstrapped version of the experimental Pyret compiler.
To run the compiler, simply execute `run-pyret.sh` shell script inside
`~/Desktop/`. The script start off the Pyret server that server the online
IDE.

Once the server is running, navigate to `http://localhost:5000/editor` to run
the online IDE.

### Demo programs
The artifact comes with several demo programs that showcase some of the features
of the Pyret IDE. The `~/Desktop/pyret-example-programs` folder contains these. 
Once the IDE is loaded, either drag-and-drop the files into the IDE or paste the program text and hit "Run" to test them out:

1. **Heap bounded stacks**: Pyret supports heap bounded stacks. `triangle-recursion.arr` demonstrates this.
3. **Synchronous loading**: Loading an external resource (such as an image) in JavaScript is an asynchronous process. Pyret is able to use Stopify primitives to synchronously load an image. `image-overlay.arr` demonstrates this.
2. **Blocking input**: Pyret is able to pause a running program and block on user input. `blocking-input-reactors.arr` demonstrates this.
2. **Animation**: Pyret is able to programmatically create animations using [reactors](https://www.pyret.org/docs/latest/reactors.html). `boids-animation.arr` demonstrates this.


## Building and Testing Stopify

From the root of the Stopify repository `~/Desktop/stopify-artifact/stopify`

```
yarn install
yarn run build

cd stopify
yarn test # This will take an hour
```

All tests should pass.
