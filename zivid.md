[OpenCL error]
An error occurred: Error occurred during initialization: An OpenCL error occurred: Failed to get platforms
Make sure the OpenCL driver is installed and working ('clinfo' needs to show at least one platform).
For more help, visit the Zivid Knowledge Base at https://support.zivid.com.

```bash
sudo add-apt-repository ppa:intel-opencl/intel-opencl
sudo apt-get update
sudo apt install intel-opencl-icd
sudo apt install clinfo
```

https://marcokhan.tistory.com/250


sudo apt-get install libtinfo5
sudo apt-get install intel-opencl-icd