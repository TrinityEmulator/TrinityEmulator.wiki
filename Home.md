# Welcome to Trinity Wiki!

Our wiki serves to provide guidance on advanced configurations and usages of Trinity, as well as reproducing the evaluation experiments dicussed in Trinity's paper. In detail, we focus on the following topics.

## [Guest OS Installation Guide](https://github.com/TrinityEmulator/TrinityEmulator/wiki/Guest-OS-Installation-Guide)
The installation process of Trinity's Guest OS is the same as that of installing [Android-x86](https://www.android-x86.org/installhowto.html) on QEMU. Our guide here aims to simplify the official document of Android-x86 to avoid some unnecessary setups.

## [Advanced Usages](https://github.com/TrinityEmulator/TrinityEmulator/wiki/Advanced-Usages)
This part of wiki gives instructions on advanced usages (e.g., `adb` connections) that you may find useful for debugging and resolving issues.

## Reproducing Results
While being a functional product, Trinity is also an academic project. Therefore, it's essential for readers of our paper to be able to reproduce our claimed results. To this end, this part of the wiki focuses on guiding interested readers to 1) generate our papers' figures with our measurement data, and 2) conduct the major experiments performed in our study. You can find them below.

### [Measurement Data and Figure Scripts](https://github.com/TrinityEmulator/EvaluationScript#readme)
  
  This page demonstrates how to generate our major figures in our paper and provides our raw evaluation data and their format explanations.

### Running Evaluation Experiments

  To conduct our experiments independently, you need to understand the setup of all the other evaluated emulators if you wish to compare Trinity's results with theirs as shown in our study. We then detail how to conduct the three major experiments discussed in Trinity's paper. In particular, we **provide short videos** to facilitate your understanding of the experiment process if possible.

- [Setup of Other Emulators](https://github.com/TrinityEmulator/TrinityEmulator/wiki/Setup-of-Other-Emulators)

  This page instructs you to set up other emulators we compare in our work, including DAOW, Bluestacks, VMWare, GAE, WSA, and QEMU-KVM, in case you want to run the experiments on the other emulators to compare the results.

- [Graphics Benchmark](https://github.com/TrinityEmulator/TrinityEmulator/wiki/Graphics-Benchmark)

  This page guides you to perform the graphics benchmark in our evaluation.
  
- [Heavy 3D Apps](https://github.com/TrinityEmulator/TrinityEmulator/wiki/Heavy-3D-Apps)

  This page tells you how to measure FPS data on different emulators when running the heavy 3D apps in our evaluation.

- [Data Teleporting *vs.* Google goldfish-pipe](https://github.com/TrinityEmulator/TrinityEmulator/wiki/Data-Teleporting-vs.-Google-goldfish-pipe)

  This page shows the tools we develop for benchmarking the data transfer efficiency of our data teleporting mechanism and the state-of-the-art Google goldfish-pipe.

## Hope You'll Enjoy the Trinity Experience!