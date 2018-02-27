# PLDI 2018 Artifact Guide

**Paper title**: Putting in All the Stops: Execution Control for JavaScript

**Authors**: Samuel Baxter, Rachit Nigam, Joe Gibbs Politz, Shriram Krishnamurthi, and Arjun Guha

**Institutions**: University of Massachusetts Amherst, University of California San Diego, and Brown University

## Quick Start

Please download the Stopify artifact Virtual Machine
([stopify-artifact-v2.ova](https://storage.googleapis.com/plasma-umass/stopify-artifact-v2.ova)) [**TODO: update to final build**].
Once downloaded, import and launch the VM in VirtualBox. By default, the VM is
allocated 4GB RAM, 2 CPUs, and a 20GB disk. Feel free to alter these settings,
but note that 4GB RAM is the minimum required to properly reproduce our
evaluation.

Once the VM is launched, follow these steps to run the Stopify artifact
evaluation.

1. Double-click `benchmark-server.sh` on the Desktop, and choose to 'Execute in
   Terminal'.

2. Launch Chrome from the Desktop, and navigate to `localhost:4997`.

- Grab some coffee. Depending on your machine, this should take roughly 6 hours.
- Once benchmarks have completed, click 'Render Results' to generate figures in
  the webpage.
- Exit Chrome.

3. Launch Firefox and navigate to `localhost:4997`.

- Grab some more coffee. This will take longer than Chrome - roughly 8-10 hours.
- Once benchmarks have completed, click 'Render Results' to generate figures,
  now displaying Firefox results in addition to those from Chrome.
- Exit Firefox.

4. Kill `benchmark-server.sh`.

5. Double-click `pyret-server.sh` on the Desktop, and choose to 'Execute in
   Terminal'.

6. Launch Chrome and navigate to `localhost:5000/editor` which will open the Pyret IDE. Try out one of the [demo programs](https://github.com/plasma-umass/stopify-aec/wiki/Overview#demo-programs) or write your own pyret programs.

## More Information

See the [Overview](https://github.com/plasma-umass/stopify-aec/wiki/Overview)
for more details about the artifact.
