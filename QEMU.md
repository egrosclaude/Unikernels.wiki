* Corriendo nginx según el tutorial

```
rumprun-bake hw_virtio ./nginx.bin bin/nginx
rumprun qemu -M 128 -i -b images/data.iso,/data -- nginx.bin -c /data/conf/nginx.conf
```

* Output de qemu relativo a USB
```    
pci0 at mainbus0 bus 0
pci0: i/o space, memory space enabled, rd/line, rd/mult, wr/inv ok
vendor 8086 product 1237 (host bridge) at pci0 dev 1 function 0 not configured
vendor 8086 product 7000 (ISA bridge) at pci0 dev 1 function 0 not configured
vendor 8086 product 7010 (IDE mass storage, interface 0x80) at pci0 dev 1 function 1 not configured
vendor 8086 product 7113 (miscellaneous bridge, revision 0x03) at pci0 dev 1 function 3 not configured
vendor 8086 product 00b8 (VGA display) at pci0 dev 2 function 0 not configured
```

Las salidas anteriores no cambian fundamentalmente reemplazando hw_virtio por hw_generic en el bake.

* Corriendo el mismo kernel en KVM
```
vendor 8086 product 1237 (host bridge) at pci0 dev 1 function 0 not configured
vendor 8086 product 7000 (ISA bridge) at pci0 dev 1 function 0 not configured
vendor 8086 product 7010 (IDE mass storage, interface 0x80) at pci0 dev 1 function 1 not configured
uhci0 at pci0 dev 1 function 2: vendor 8086 product 7020 (rev.0x01=
uhci0: interrupting at pausebreak
usb0 at uhci0: USB revision 1.0
panic: kernel diagnostic assertion "xfer->ux_bus->ub_usedma == false" failed: file "/data/home/oso/Rump/rumprun/src-netbsd/sys/rump/dev/lib/libusb/../../../../dev/usb/usbdi.c", line 413
rump kernel halting...
PANIC: rumpuser panic
halted
```