# PLDI 2018 Artifact Guide

**Paper title**: Putting in All the Stops: Execution Control for JavaScript

**Authors**: Samuel Baxter, Rachit Nigam, Joe Gibbs Politz, Shriram Krishnamurthi, and Arjun Guha

**Institutions**: University of Massachusetts Amherst, University of California San Diego, and Brown University

## Getting Started

1. We have a short, narrated video that demonstrates what Stopify does. ([YouTube](https://youtu.be/5gFHXxZrL-A))

2. The Stopify website hosts a demo. ([stopify.org](http://www.stopify.org))

3. The submitted version of the paper (with some light copyediting) describes our evaluation methodology. ([arXiv](https://arxiv.org/abs/1802.02974))

4. To reproduce the graphs in the paper, download the Stopify artifact VM. ([https://storage.googleapis.com/plasma-umass/stopify-artifact-v2.ova](stopify-artifact-v2.ova)).

## About the Artifact Virtual Machine

We have provided an OVA file that creates a VirtualBox VM with everything needed
to run Stopify and its benchmarks. After launching the VM, there are two
directories that contain the components of this artifact.

- `~/Desktop/stopify-artifact/` contains Stopify's source code, an automated
  benchmark harness, and precompiled, pre-Stopified benchmarks to reproduce the
  evaluation section of the accepted version of the paper.
- `~/Desktop/pyret-artifact/` contains a modified prototype of the Pyret
  language's compiler, bootstrapped using Stopify. Both the output of this
  compiler *and the compiler itself* are instrumented using Stopify to be
  pausable in a Web page. This directory includes a server to locally demo this
  Pyret+Stopify prototype in a Web programming environment.

### Installed Software

**Web Browsers**

- Chrome 63
- Firefox 58

**R Packages**
[FILL]

## Running the Experiments

The VM contains pre-compiled, pre-stopified version of the benchmarks needed
to run the harness. To start the benchmarking server, simply run the
`./benchmark-server.sh` in `~/Desktop`.

Once the server the server is running, navigate to [](localhost:4997).
Navigating to this page automatically invokes the benchmark harness, gathering
results for whichever browser is being used. When all benchmarks have
completed, generate figures by pressing the **Render Results** button. This
button will produce Figures 2(a), 2(b), 2(c), 8, 10, and 12 in the accepted
version of the paper. Note that each browser gathers partial results for
reproducing these figures, and the results per browser persist.

The evaluation data is stored in a sqlite DB in the
`./stopify-artifact/stopify/stopify/benchmarks/harness/` folder. If you want to
do a clean run of the harness, please follow the directions in the
[README](https://github.com/plasma-umass/stopify-aec#stopify-benchmarks) for
the benchmarks repository.

## Pyret demo

The artifact contains Pyret's online IDE built using Stopify. The IDE
internally uses Stopify's stack saving mechanism instead of Pyret own
mechanism.

### Running
The VM contains a bootstrapped version of the experimental Pyret compiler.
To run the compiler, simply execute `run-pyret.sh` shell script inside
`~/Desktop/`. The script start off the pyret server that server the online
IDE.

Once the server is running, navigate to [](http://localhost:5000/editor) to
run the online IDE.

### Demo programs
The artifact comes with several demo programs that showcase some of the features
of the Pyret IDE:

1. Deep stacks:
2. Reactors:
3. Sync loading:


## Building and Testing Stopify

From the root of the Stopify repository `~/Desktop/stopify-artifact/stopify`

```
yarn install
yarn run build

cd stopify
yarn test
```

All tests should pass.

### Manually Compiling with Stopify

The VM includes pre-Stopified sources of all benchmarks in the evaluation for
your convenience. If you would like to recompile them using the Stopify
compiler, see the **Stopify CLI** section of Stopify's
[README](https://github.com/plasma-umass/Stopify/blob/master/README.md#stopify-cli).

## About the Stopify Web Demo

[This website](http://www.stopify.org) hosts a Web demo of Stopify's
functionality. The site uses a different version of the Stopify compiler than
that contained in the artifact VM, but is meant to demonstrate the debugging
support Stopify enables.
