## Experimental Setup

Please refer to the [wiki for graphics benchmark](https://github.com/TrinityEmulator/TrinityEmulator/wiki/Graphics-Benchmark) for hardware requirements. To run the experiments, you should also download the game apps (Arena of Valor, Free Fire, Knives Out, Infinity Ops, and Shadow Gun) first. We next show you how to record FPS data for different emulators when running game apps. Specifically, we use [@Solopi](https://github.com/alipay/SoloPi), a well-designed industry-level app testing tool,  to record FPS data on almost all emulators except DAOW and Bluestacks, because these two emulators lack critical system components for Solopi to function properly. FPS recording for the two emulators is done with [@MSI Afterburner](https://www.msi.com/Landing/afterburner/graphics-cards).

## Recording FPS Data with Solopi

1. Download the [Solopi](https://github.com/alipay/SoloPi/releases/download/v0.11.2/SoloPi_0.11.2.apk) apk.

2. Install Solopi through `adb install`. For establishing `ADB` connection, refer to [this page](https://github.com/TrinityEmulator/TrinityEmulator/wiki/Advanced-Usages#adb-connection).

3. Follow the video below for how to record FPS data when running game apps.

[<img src=https://user-images.githubusercontent.com/96227984/162611365-f6aae6b7-018a-468d-839c-92e930f74ed2.jpg width=45%>](https://drive.google.com/file/d/1EBfgCEEjWSWph9FxrKHpqJxccdsKppb_/preview)

4. After the experiment with an app is done, you can use `adb pull /path/to/solopi/recording ./` to pull data from the emulator to the host directory.

## Recording FPS Data with MSI Afterburner

1. Download [here](https://www.msi.com/Landing/afterburner/graphics-cards). During installation, you'll be asked to install RivaTuner, please accept the installation as well.

2. 

