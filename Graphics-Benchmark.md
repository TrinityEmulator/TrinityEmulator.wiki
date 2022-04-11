## Experimental Setup

Graphics benchmarks evaluate the full potential of a graphics system. ***Therefore, the results are heavily related to your host machine's hardware configurations.*** In Trinity's paper, we use a high-end and a low/middle-end PC for evaluation. Their configuraions are as follows.

- High-end PC

  - CPU: 6-core Intel i7-8750H CPU @2.2 GHz
  - Memory: 16 GB RAM (DDR4 2666 MHz)
  - GPU: NVIDIA GTX 1070 MAX-Q
  - Display: 1920x1080

- Low/middle-end PC

  - CPU: 4-core Intel i5-9300H CPU @2.4 GHz
  - Memory: 8GB RAM (DDR4 2666 MHz)
  - GPU: Intel UHD Graphics 630
  - Display: 1920x1080

**NOTE:** the evaluation results are also subjected to the machine state. If your PC is overheating and thus performs some kind of performance throttling, the results may be quite low as the benchmarks test the extreme performance of your machine. 

**In particular, make sure you are using the correct GPU to run the evaluated emulators if your PC has both a dedicated and integrated GPU, which can be examined at Windows' `Task Manager` when you turn on the `GPU Engine` tab. If the used GPU is not desirable, change the default GPU for running the emulators using NVIDIA's `Control Panel`** (see [here](https://www.techadvisor.com/how-to/pc-components/how-set-default-graphics-card-3612668/)). 


## Running 3DMark

Follow the video below to run 3DMark.

[<img src=https://user-images.githubusercontent.com/96227984/162606843-25820ee7-8d8a-45b2-b24c-c5bdf72bc346.jpg width=45%>](https://drive.google.com/file/d/1sZZ3DQ1MCg8nwIciaovTF-9MUHgWTKj2/preview)

## Running GFXBench

Follow the video below to run GFXBench.

[<img src=https://user-images.githubusercontent.com/96227984/162608520-de9e2303-cab1-4023-bfbb-e7bccb504091.jpg width=45%>](https://drive.google.com/file/d/1ppN-E9iRHLEEtwunghL373bVfoL9Tgu6/preview)

## Special Notes

- If you find that Google Play "crashes" on Trinity during login, simply wait for a second and retry it later. This is mostly because Google Play is updating itself as Trinity does not host the latest Google Play.

- Bluestacks needs some special tweaks of options to run 3DMark and GFXBench. In the "Settings" page, go to "Graphics" and set "Graphics engine mode" to "Compatibility" to run 3DMark, to "Performance" to run GFXBench. Otherwise, the tests cannot be successfully run.

- Not all emulators can run the tests, please refer to our paper's `Figure 4` and `Figure 5` for more details.