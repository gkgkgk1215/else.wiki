***GUI setting

Install Windows X Server [VcXsrv](https://sourceforge.net/projects/vcxsrv/)

Add two lines to bash
```bash
export DISPLAY="`grep nameserver /etc/resolv.conf | sed 's/nameserver //'`:0"
export LIBGL_ALWAYS_INDIRECT=
```

When starting VcXsrv, uncheck "Native OpenGL"