This page instructs you to set up other emulators we compare in our work, including DAOW, Bluestacks, VMWare, GAE, WSA, and QEMU-KVM. 

***This is in case you want to run the experiments on the other emulators to compare the results***. 

Note that the setup of different emulators can be very different and tricky sometimes, and we may have left out certain details. If you do not wish to go through all the troubles, feel free to skip this. If you encounter some problems not described here, please contact us.

## DAOW

- **Download Link**

  [https://www.gameloop.com/product/tencent-gaming-buddy](https://www.gameloop.com/product/tencent-gaming-buddy)

- **Configurations**

  1. First enter settings.
 
      <img src=https://user-images.githubusercontent.com/96227984/162576206-da1e5067-3cb1-4df6-a5e2-f8b318eaad1e.png width=45%>

  2. Edit the settings as suggested by the figure below.

     <img src=https://user-images.githubusercontent.com/96227984/162576624-8bbdf842-31c4-4910-bb36-697d5f2b00be.png width=45%>

- **`ADB` Connection**

  1. First you need to make sure `adb` permission has been turned on as shown in the figure above.

  2. DAOW does not allow conventional `adb` connections, you need to use the `adb.exe` packed with the binary files (normally in `C:/Program Files/TxGameAssistant/ui/adb.exe`). However, before you can establish actual connections, you'll have to start some apps first, e.g., Google Play Store.

  3. Establish `adb` connection through `adb.exe connect localhost`.

- **Other Notes**

  1. You may not find your installed apps anywhere. In this case, start the Google Play Store from DAOW, and then press the `back` button in the upper right corner as shown below.

     <img src=https://user-images.githubusercontent.com/96227984/162577252-66a84e0a-0cec-4ddb-963f-cc2acf76bd89.png width=45%>

     <img src=https://user-images.githubusercontent.com/96227984/162577302-88d81931-2e48-4bba-b37a-681633293b5c.png width=45%>

## Bluestacks

- **Download Link**

  [https://www.bluestacks.com/bluestacks-5.html](https://www.bluestacks.com/bluestacks-5.html)

- **Configurations**

  1. First enter settings.
 
     <img src=https://user-images.githubusercontent.com/96227984/162577545-9c9f8811-5d03-497e-ba5a-2a29a3c96283.png width=45%>

  2. Edit the settings as suggested by the figure below.

     <img src=https://user-images.githubusercontent.com/96227984/162577649-16e49aa2-8cfc-4238-a4cf-3c9d11953dde.png width=45%>

     <img src=https://user-images.githubusercontent.com/96227984/162577665-704cd5c2-addb-4874-a8d0-bc2cd2e746ac.png width=45%>
   
     <img src=https://user-images.githubusercontent.com/96227984/162577684-839b5876-15b7-4e49-aa25-6aab9149432b.png width=45%>

- **`ADB` Connection**

  1. First you need to make sure `adb` permission has been turned on as shown in the figure above.

     <img src=https://user-images.githubusercontent.com/96227984/162577797-e5611054-4bbd-4cca-b2fe-628e78894b90.png width=45%>

  2. Establish connection through `adb connect 127.0.0.1:5555`.

