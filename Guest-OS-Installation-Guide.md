# Guest OS Installation Guide

## Before Installation

Before you begin the installation, it's necessary to make sure the following requirements are met:

- Your hardware and software settings should conform to that specified in [README](https://github.com/TrinityEmulator/TrinityEmulator#readme).

- You should turn off Windows' Hyper-V if it's enabled as it inherently conflicts with Intel HAXM. Try the following commands in Windows Terminal: 
    ```
    bcdedit /set hypervisorlaunchtype off
    DISM /Online /Disable-Feature:Microsoft-Hyper-V
    ```
    To turn Hyper-V back on later if you need, try:
    ```
    bcdedit /set hypervisorlaunchtype auto
    Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
    DISM /Online /Enable-Feature /All /FeatureName:Microsoft-Hyper-V
    ```

## Installation Steps

1. Run Trinity through our provided Batch file. At the grub interface, select the last option---Installation - Install Android-x86 to harddisk
<div align=center>
<img  src="https://user-images.githubusercontent.com/96227984/162376653-15f12409-6877-43ee-820b-22d24e3af72c.png" width=30%> 
</div>


2. Select Create/MOdify partitions to configure the harddisk.
<div align=center>
<img src="https://user-images.githubusercontent.com/96227984/162377068-ac9feb00-fc49-47c5-a236-223317c0fc84.png" width=30%> 
</div>

3. Use GPT.
<div align=center>
<img src="https://user-images.githubusercontent.com/96227984/162377873-81c38775-a19d-450b-9ff1-bb2424dbad70.png" width=30%> 
</div>

4. Here you'll create a functional disk, use the left/right keys to navigate and select New (i.e., press `Enter` when you navigate to the option).
<div align=center>
<img src="https://user-images.githubusercontent.com/96227984/162378176-f893e376-1f5b-421b-8223-763baf211e93.png" width=30%> 
</div>

5. You'll be asked to type in specific configurations (e.g., sector size) of the disk, you can simply press `Enter` to all the configurations so as to set them to the default values.

6. After the configurations are done, you need to Write the disk.
<div align=center>
<img src="https://user-images.githubusercontent.com/96227984/162378530-09d6e5e8-5678-469a-8d96-eaaa0c65eb71.png" width=30%> 
</div>

7. Type `yes` and press `Enter` to confirm write.

8. Select Quit to finish disk setup.
<div align=center>
<img src="https://user-images.githubusercontent.com/96227984/162378876-2bcf313f-2af9-435d-8f35-e55d6ef2c9df.png" width=30%> 
</div>

9. You can see here a partition has been set up. Directly press `Enter` to continue.
<div align=center>
<img src="https://user-images.githubusercontent.com/96227984/162379279-75c42f34-2d85-4b2a-a2f1-6c5392dfb72f.png" width=30%> 
</div>

10. Select the ext4 filesystem. Use up/down keys to navigate the options.
<div align=center>
<img src="https://user-images.githubusercontent.com/96227984/162379414-430a6fc6-704b-4cb7-b2c5-c7e97cb1844c.png" width=30%> 
</div>

11. Next, you'll be asked to configure the boot options. For all the configurations, **SELECT YES AND PRESS ENTER**.

12. Disk write begins.
<div align=center>
<img src="https://user-images.githubusercontent.com/96227984/162379764-775a88fa-f29a-472f-92f3-26469c7ff014.png" width=30%> 
</div>

13. All done! Enjoy Trinity now. We recommend rebooting first instead of directly running as the resolution may be low if you choose to directly run (if that happens, an additional reboot can solve that).
<div align=center>
<img src="https://user-images.githubusercontent.com/96227984/162379853-fb21ec61-5fa4-4a8a-8c10-25b9911c53cc.png" width=30%> 
</div>


