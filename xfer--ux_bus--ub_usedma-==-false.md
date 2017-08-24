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
## usbdi.c

https://nxr.netbsd.org/xref/src/sys/dev/usb/usbdi.c#390
```
390 static void *
391 usbd_alloc_buffer(struct usbd_xfer *xfer, uint32_t size)
392 {
393 	KASSERT(xfer->ux_buf == NULL);
394 	KASSERT(size != 0);
395 
396 	xfer->ux_bufsize = 0;
397 #if NUSB_DMA > 0
398 	struct usbd_bus *bus = xfer->ux_bus;
399 
400 	if (bus->ub_usedma) {
401 		usb_dma_t *dmap = &xfer->ux_dmabuf;
402 
403 		int err = usb_allocmem_flags(bus, size, 0, dmap, bus->ub_dmaflags);
404 		if (err) {
405 			return NULL;
406 		}
407 		xfer->ux_buf = KERNADDR(&xfer->ux_dmabuf, 0);
408 		xfer->ux_bufsize = size;
409 
410 		return xfer->ux_buf;
411 	}
412 #endif
413 	KASSERT(xfer->ux_bus->ub_usedma == false);
414 	xfer->ux_buf = kmem_alloc(size, KM_SLEEP);
415 	xfer->ux_bufsize = size;
416 	return xfer->ux_buf;
417 }
```

## usbdivar.h
https://nxr.netbsd.org/xref/src/sys/dev/usb/usbdivar.h#248

```
248 struct usbd_xfer {
249 	struct usbd_pipe       *ux_pipe;
250 	void		       *ux_priv;
251 	void		       *ux_buffer;
252 	kcondvar_t		ux_cv;
253 	uint32_t		ux_length;
254 	uint32_t		ux_actlen;
255 	uint16_t		ux_flags;
256 	uint32_t		ux_timeout;
257 	usbd_status		ux_status;
258 	usbd_callback		ux_callback;
259 	volatile uint8_t	ux_done;
260 	uint8_t			ux_state;	/* used for DIAGNOSTIC */
261 #define XFER_FREE 0x46
262 #define XFER_BUSY 0x55
263 #define XFER_ONQU 0x9e
264 
265 	/* For control pipe */
266 	usb_device_request_t	ux_request;
267 
268 	/* For isoc */
269 	uint16_t	       *ux_frlengths;
270 	int			ux_nframes;
271 
272 	const struct usbd_pipe_methods *ux_methods;
273 
274 	/* For memory allocation and softc */
275 	struct usbd_bus        *ux_bus;
276 	usb_dma_t		ux_dmabuf;
277 	void		       *ux_buf;
278 	uint32_t		ux_bufsize;
279 
280 	uint8_t			ux_rqflags;
281 #define URQ_REQUEST	0x01
282 
283 	SIMPLEQ_ENTRY(usbd_xfer)
284 				ux_next;
285 
286 	void		       *ux_hcpriv;	/* private use by the HC driver */
287 	uint8_t			ux_hcflags;	/* private use by the HC driver */
288 #define UXFER_ABORTING	0x01	/* xfer is aborting. */
289 #define UXFER_ABORTWAIT	0x02	/* abort completion is being awaited. */
290 	kcondvar_t		ux_hccv;	/* private use by the HC driver */
291 
292 	struct callout		ux_callout;
293 };
294 
```
## Buscando usedma
https://nxr.netbsd.org/search?q=ub_usedma&project=src&defs=&refs=&path=&hist=

```
Searched full:ub_usedma (Results 1 - 11 of 11) sorted by relevancy

   /src/sys/dev/usb/ -
----
usbdi.c 	
400 if (bus->ub_usedma) {
413 KASSERT(xfer->ux_bus->ub_usedma == false);
434 if (bus->ub_usedma) {
441 KASSERT(xfer->ux_bus->ub_usedma == false);

usbdivar.h 	
161 bool	ub_usedma;	/* Does this HC support DMA */ member in struct:usbd_bus 

xhci.c 	
910 sc->sc_bus.ub_usedma = true;
916 sc->sc_bus2.ub_usedma = true;

motg.c 	
475 sc->sc_bus.ub_usedma = false;

ohci.c 	
817 sc->sc_bus.ub_usedma = true;

uhci.c 	
582 sc->sc_bus.ub_usedma = true;

ehci.c 	
482 sc->sc_bus.ub_usedma = true;

  /src/sys/rump/dev/lib/libugenhc/ -
----
ugenhc.c 	
957 sc->sc_bus.ub_usedma = false;

  /src/sys/external/bsd/dwc2/ -
----
dwc2.c 	
1264 sc->sc_bus.ub_usedma = true;

  /src/sys/arch/mips/adm5120/dev/ -
----
ahci.c 	
264 sc->sc_bus.ub_usedma = true;

  /src/sys/dev/ic/ -
----
sl811hs.c 	
1260 sc->sc_bus.ub_usedma = false;

Completed in 331 milliseconds 
```
- Setean `ub_usedma = false` los fuentes motg.c y ugenhc.c
- De https://nxr.netbsd.org/xref/src/sys/rump/dev/lib/libugenhc/ugenhc.c:
```/*
     59  * This rump driver attaches ugen as a kernel usb host controller.
     60  * It's still somewhat under the hammer ....
     61  */
``` 

## Del libro de Antti

>3.10

>Hardware Devices: A Case of USB

>A general purpose OS kernel USB driver stack may choose to export USB device
access to userspace via the USB generic driver, or ugen. After ugen attaches to
a USB bus node, it provides access to the attached hardware (i.e. not the entire
USB bus) from userspace via the /dev/ugen<n> device nodes and read/write/ioctl
calls. Providing access via a device node means that any entity on the host with
the appropriate privileges to access the device node may communicate with the 
hardware without having full access to the device registers. A key point is that
the USB protocol offered by ugen is essentially unchanged from the USB hardware
protocol. This protocol compatibility allows preexisting kernel drivers to use ugen
without protocol translation.

>At the root of the USB bus topology is a USB host controller. It controls all traffic
on the USB bus. All device access on the bus is done through the host controller
using an interface called USBDI, or USB Driver Interface. The role of the host
controller, along with ugen, is a detail which makes USB especially suitable for
userspace drivers: we need to implement a host controller which maps USBDI to
the ugen device node instead of having to care about all bus details.

>We implemented a host controller called ugenhc. When the kernel’s device autocon-
figuration subsystem calls the ugenhc driver to probe the device, the ugenhc driver
tries to open /dev/ugen on the host. If the open is successful, the host kernel has
attached a device to the respective ugen instance and ugenhc can return a successful
match. Next, the ugenhc driver is attached in the rump kernel, along with a USB
bus and a USB root hub. The root hub driver explores the bus to see which devices
are connected to it, causing the probes to be delivered first to ugenhc and through
/dev/ugen to the host kernel and finally to the actual hardware. The device driver
instance can be used from the rump kernel just like any other device driver, e.g.
USB network interfaces can be used by the networking stack to shuffle packets.

>3.10.1

>Conclusions of the USB Approach

>The USB approach is not recommended for hooking device drivers to rump kernels.
To implement ugenhc, support for the USB protocol stack must already exist on the
host. Even though USB is supported by many hosts, the current implementation
of ugenhc is still NetBSD-specific. Furthermore, we found that though in theory 
access through /dev/ugen is safe, during development we were able to tickle the
host’s USB protocol stack in surprising ways causing host kernel panics. Supposedly,
this instability is caused by the compound effect of both the USB protocol stack
implementation being huge, and accessing it via /dev/ugen not being the frequently
exercised access path.

