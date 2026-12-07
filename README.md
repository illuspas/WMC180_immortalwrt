# ImmortalWrt Firmware for WMC180
![](screenshot.png)

## 版本说明
- 主线uboot
- 按键，LED，WIFI，LAN全部可用
- 全部软件可在线安装，kmod正常安装
- 保留原系统前几个分区表，剩余空间全部可用
  
## 刷机步骤
- 先root你的设备
- telnet进系统后，通过dd刷入wmc180_uboot_custom_v4_padded.bin 到 mtd0分区覆盖原厂uboot
- 拆机接ttl，tftp线刷immortalwrt-ramips-mt7621-tplink_wmc180-squashfs-factory.bin
