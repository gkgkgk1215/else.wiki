[OpenCL error]
An error occurred: Error occurred during initialization: An OpenCL error occurred: Failed to get platforms
Make sure the OpenCL driver is installed and working ('clinfo' needs to show at least one platform).
For more help, visit the Zivid Knowledge Base at https://support.zivid.com.

```bash
sudo apt install clinfo
sudo apt-get install libtinfo5
sudo apt-get install intel-opencl-icd
```

https://support.zivid.com/v2.4/getting-started/software-installation/gpu/install-opencl-drivers-ubuntu.html
https://support.zivid.com/v2.4/support/clinfo-does-not-print-anything.html
https://github.com/intel/compute-runtime/releases