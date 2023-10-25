There is an error on the Raspberry Pi Bookworm build of wayfire so that there is no `wayfire.pc` file at `/usr/share/pkgconfig/`
this means wayfire-plugins extra cannot be built, to fix this,
copy `/usr/lib/aarch64-linux-gnu/pkgconfig/wayfire.pc` to `/usr/share/pkgconfig/wayfire.pc`    
and install `libwlroots-dev` and `libwf-config-dev`
```
sudo apt install libwlroots-dev libwf-config-dev
```
before continuing with the build normally.

```
git clone https://github.com/WayfireWM/wayfire-plugins-extra && cd wayfire-plugins-extra
meson build --prefix=/usr --buildtype=release
ninja -C build && sudo ninja -C build install
```