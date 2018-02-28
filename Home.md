# PLDI 2018 Artifact Guide

**Paper title**: Putting in All the Stops: Execution Control for JavaScript

**Authors**: Samuel Baxter, Rachit Nigam, Joe Gibbs Politz, Shriram Krishnamurthi, and Arjun Guha

**Institutions**: University of Massachusetts Amherst, University of California San Diego, and Brown University

## Introduction to Stopify

- We have a short, narrated video that demonstrates what Stopify does. ([YouTube](https://youtu.be/5gFHXxZrL-A))

- The submitted version of the paper (with some light copyediting) describes our evaluation methodology. ([arXiv](https://arxiv.org/abs/1802.02974))

## Artifact Setup

You will need a 64-bit operating system with 8 GB RAM to run the artifact VM.

1. Install [VirtualBox](https://www.virtualbox.org/wiki/Downloads)

2. Download the Stopify artifact VM
([stopify-artifact-v4.ova](https://storage.googleapis.com/plasma-umass/stopify-artifact-v4.ova)) and import it into VirtualBox.

**NOTE:** Post-deadline, we have uploaded a new VM image ([stopify-artifact-v5.ova](https://storage.googleapis.com/plasma-umass/stopify-artifact-v5.ova)) with VirtualBox guest-additions pre-installed for a nicer reviewer experience.

The VM is configured with 2 virtual CPUs and 4 GB RAM. (These are minimum requirements to run our benchmarks in the VM.) In addition, the VM exposes a web server on port 8080.

## Graph Reproduction Guide

The Stopify paper runs each benchmark 10 times using the four major browsers and a ChromeBook. The total running time of all experiments exceeded 150 hours at the time of submission. With the right hardware, it should be possible to fully reproduce these results. We've configured the VM to allow you to reproduce a representative subset of the experiments.

The VM has Firefox and Chrome installed and is configured to run each benchmark three times. The total running time on each browser should be less than **12 hours**.

To reproduce the graphs, follow these steps within the VM:

1. Double-click `benchmark-server.sh` on the Desktop, and select *Execute in
   Terminal*.

2. Launch Chrome from the Desktop, and navigate to `localhost:4997`.

3. Wait for 8--12 hours. Sorry!

4. Once complete, a *Render Results* button will appear on the page. Click this button to generate the graphs in the paper.

You can repeat these steps with Firefox instead of Chrome within the VM. We recommend using Chrome first because it is considerably faster.

### Expected Differences from the paper

Using the VM, you will not be able to reproduce exact graphs in the paper. Here are the differences we expect you to find:

1. Figure 2a: should be reproducible.
2. Figure 2b: compares Chrome to Edge -- cannot be fully reproducible in VM.
3. Figure 2c: compares Chrome to Edge -- cannot be fully reproducible in VM.
4. Figure 8: can reproduce the lines for Chrome and Firefox. However, the median slowdowns will be slightly higher due to cache effects.
5. Figure 10: should be reproducible.
6. Figure 12: can reproduce the lines for Chrome and Firefox.

The page [[Expected Results on VM]] has graphs that we generated on the VM, where the physical machine was had a Core i5-4690K processor with 16GB RAM.

## Pyret + Stopify

The VM includes a version of the Pyret IDE that uses Stopify. To start it:

1. Kill `benchmark-server.sh` if it is running

2. Double-click `pyret-server.sh` on the Desktop, and choose *Execute in
   Terminal*.

3. Using Chrome, visit `localhost:5000/editor`. Try out one of the [demo programs](https://github.com/plasma-umass/stopify-aec/wiki/Extended-Evaluation-Guide#demo-programs).

This version of the Pyret IDE has a few limitations. Notably, the error messages are not very good. However, you should find the IDE responsive and that long-running program can be killed gracefully.

## Stopify Demo Website

[stopify.org](http://www.stopify.org) has a cloud-hosted demo of Stopify that supports a subset of the languages in our evaluation. There are several pre-filled programs that you can run. Some languages support single-stepping and breakpointing. If you choose to modify a program or write your own program, note that compilation time is quite slow (over a minute in some cases). This is because the demo does whole-program compilation and uses Google Cloud Functions, which are resource-constrained.