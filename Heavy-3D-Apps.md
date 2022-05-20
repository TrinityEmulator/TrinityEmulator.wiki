## Experimental Setup

Please refer to the [wiki for graphics benchmark](https://github.com/TrinityEmulator/TrinityEmulator/wiki/Graphics-Benchmark) for hardware requirements. 

To run the experiments, you should also download the game apps (Arena of Valor, Free Fire, Knives Out, Infinity Ops, and Shadow Gun) first. 

To fully demonstrate Trinity's power, you should adjust the graphics settings of the games to the highest quality and refresh rate (60 Hz) if possible. Further, if certain game apps crash on Trinity, please retry it several times. This may be caused by some random bugs in the not-yet-fully-mature system.

We next show you how to record FPS data for different emulators when running game apps. Specifically, we use [@Solopi](https://github.com/alipay/SoloPi), a well-designed industry-level app testing tool, to record FPS data on almost all emulators except DAOW and Bluestacks. This is because these two emulators lack critical system components for Solopi to function properly. FPS recording for the two emulators is done with [@MSI Afterburner](https://www.msi.com/Landing/afterburner/graphics-cards).

## Recording FPS Data with Solopi

1. Download the [Solopi](https://github.com/alipay/SoloPi/releases/download/v0.11.2/SoloPi_0.11.2.apk) apk.

2. Install Solopi through `adb install`. For establishing `ADB` connection, refer to [this page](https://github.com/TrinityEmulator/TrinityEmulator/wiki/Advanced-Usages#adb-connection).

3. Follow the video below for how to record FPS data when running game apps.

    [<img src=https://user-images.githubusercontent.com/96227984/162611365-f6aae6b7-018a-468d-839c-92e930f74ed2.jpg width=45%>](https://drive.google.com/file/d/1EBfgCEEjWSWph9FxrKHpqJxccdsKppb_/preview)

4. After the experiment with an app is done, you can use `adb pull ${/path/to/solopi/recording} ./` to pull data from the emulator to the host directory, where `${/path/to/solopi/recording}` is the path of stored FPS recording data as shown in the video.

## Recording FPS Data with MSI Afterburner

1. Download [here](https://www.msi.com/Landing/afterburner/graphics-cards). During installation, you'll be asked to install RivaTuner, please accept the installation as well.

2. Open Afterburner and click the `settings` button.

    <img src=https://user-images.githubusercontent.com/96227984/162612566-20e3b37c-f27f-4cc4-8726-238386b46e21.png width=45%>

3. Go to the `Monitoring` tab, and check `Log history to file`. Set the hotkeys for begin and end logging as you wish.

    <img src=https://user-images.githubusercontent.com/96227984/162612655-32247e6d-fea2-4168-965c-b84c0e596831.png width=45%>

4. Check Framerate monitoring.

    <img src=https://user-images.githubusercontent.com/96227984/162612794-ff54682e-d851-4e95-ac89-8cf438af3352.png width=45%>

3. Close settings and click the `monitor` button here.

    <img src=https://user-images.githubusercontent.com/96227984/162612500-8cf32d28-fc2a-4797-8270-61a580774c09.png width=45%>

4. Use your set hotkeys to begin/end logging when running DAOW or Bluestacks. The log file is stored in the path set in step 3, see there.

    <img src=https://user-images.githubusercontent.com/96227984/162612732-1187fbf8-6cd6-4951-92cc-69db048b8ddc.png width=45%>


## Special Notes

1. GAE maps `localhost` (i.e., `127.0.0.1`) to `10.0.2.2`. Therefore, if you wish to use Solopi on GAE, you should go to Solopi's `Settings` (upper right corner of the app), and edit the `ADB debug address` option to `10.0.2.2:5555`. You do not need to `adb tcpip 5555` for GAE.

3. If you still cannot get Solopi working, try change go to Solopi's `Settings` (upper right corner of the app), and edit the `ADB debug address` option to `localhost:4444` (ports other than 5555 should also be acceptable). And Enter `adb tcpip 4444` in your Windows terminal after you establish `ADB` connection. Then, retry the process again.

3. To run Knives Out on Trinity, make sure you have first turned on the `Magnify with Button` option in the Accessibility setting as follows.

   
    <img width="45%" src="https://user-images.githubusercontent.com/96227984/169561504-aa9009eb-866e-42d1-9f21-93da2d214ca0.png">

    <img width="45%" src="https://user-images.githubusercontent.com/96227984/169561599-e019c2ec-3bdf-425f-8b08-73da047e2e32.png">

    <img width="45%" src="https://user-images.githubusercontent.com/96227984/169561664-07954da5-3766-481b-9378-b3018ce8da81.png">

