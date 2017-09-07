[Video baremetal en PC](https://youtu.be/ZIIXVaTovck)

Demostramos la creación de un unikernel capaz de ser ejecutado sobre bare metal. La aplicación lee un archivo de un file system incluido en el unikernel.

## Aplicación
```
$ cat hello.c
#include <stdio.h>
#include <stdlib.h>
char buf[100];
main() {
	FILE *fp;
	if((fp = fopen("data/hello.txt","r")) == NULL) {
		perror("Falló la apertura");
		exit(1);
	}
	if(fread(buf, 1, 100, fp) < 0) {
		perror("Falló la lectura");
		exit(1);
	}

	printf("%s\n", buf);
	exit(0);
}
```
## Creación del file system
El directorio data/ contiene los archivos para que la aplicación lea. El script x86_64-rumprun-netbsd-cookfs crea un ELF (que llamamos s0.fs) conteniendo el file system con raíz en data/.
```
    mkdir -p images/data
    echo "Hola, mundo de los unikernels!" > images/data/hello.txt
    cd images/
    x86_64-rumprun-netbsd-cookfs s0.fs  data/
```
Al tiempo de ejecución, el unikernel montará el file system en un directorio cuyo nombre es el mismo
que se indicó en el comando cookfs.

## Cross-compilación de la aplicación
```
x86_64-rumprun-netbsd-gcc hello.c -o hello
```

## Creación de la imagen del unikernel
```
cd ..
rumprun-bake \
          -m 'remove -lrumpdev_pci_hdaudio' \
          -m 'remove -lrumpdev_hdaudio_hdafg' \
          -m 'remove -lrumpdev_pci_ohci' \
          -m 'remove -lrumpdev_pci_usbhc' \
          -m 'add images/s0.fs' \
          hw_generic kernel.bin hello
```
Aquí se quitan del rump kernel varios drivers, como el de audio y el de USB, porque en el hw real traen problemas. Se agrega el file system creado anteriormente. La imagen contiene la aplicación hello anteriormente cross-compilada y todo el conjunto se llama kernel.bin.

## Configuración de booteo
```
echo '
set timeout=0
set default=0

menuentry "unikernel" {
    multiboot /boot/kernel.bin
    boot
}
' > grub.cfg
```

## Creación de imagen iso booteable
```
mkdir -p iso/boot/grub/
cp grub.cfg iso/boot/grub/grub.cfg
cp kernel.bin iso/boot/kernel.bin
grub-mkrescue -o multiboot.iso iso/
```

## Grabación de la imagen en medio booteable
```
$ lsblk
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
sda      8:0    0  74.5G  0 disk 
├─sda1   8:1    0   3.9G  0 part [SWAP]
└─sda2   8:2    0  70.6G  0 part /
sdb      8:16   0 931.5G  0 disk 
├─sdb1   8:17   0   100M  0 part 
└─sdb2   8:18   0 931.4G  0 part 
sdc      8:32   1   7.2G  0 disk 
└─sdc1   8:33   1   7.2G  0 part /media/oso/USB Stick
sr0     11:0    1  1024M  0 rom 
```
El pendrive ha sido localizado como /dev/sdc. Se graba la imagen con 
```
sudo dd bs=4M if=multiboot.iso of=/dev/sdc
```
![](https://github.com/egrosclaude/Unikernels/raw/master/Screenshot_vm1_2017-09-07_09:55:45.png)

## Escritura
Si la aplicación necesitara escribir podría acceder a /tmp/, que
seguramente es de lectura y escritura (en RAM). El FS en RAM que se
genera en el paso 2- es unicamente de lectura (verificar).


## Drivers

Listado de drivers. Utiles para recordar que sacar o poner:
```
oso@gabi ~/Rump/rumprun/src-netbsd/sys/rump $
../../../obj-amd64-hw/rumptools/rumpmake rumpdescribe | grep -v "===>"
rump                     Rump kernel base
rumpdev                  Rump kernel device faction
rumpnet                  Rump kernel networking faction
rumpvfs                  Rump kernel file system faction
rumpdev_audio            Audio support (incl. /dev/audio and /dev/mixer)
rumpdev_bpf              Berkeley Packet Filter
rumpdev_cgd              Cryptographic disk driver (block device crypto layer)
rumpdev_disk             Disk-like device support (used e.g. by file systems)
rumpdev_dm               Device-mapper driver (for LVM)
rumpdev_drvctl           /dev/drvctl driver
rumpdev_fss              File system snapshot device
rumpdev_md               Memory disk device driver
rumpdev_netsmb           SMB protocol communicator (required by SMB/CIFS)
rumpdev_pad              Pseudo Audio Device
rumpdev_pud              Userspace character and block driver framework
rumpdev_putter           User/kernel protocol transporter (for puffs and pud)
rumpdev_raidframe        RAIDframe (software RAID)
rumpdev_rnd              /dev/{,u}random
rumpdev_scsipi           SCSI & ATAPI mid-layer
rumpdev_sysmon           System monitoring and power management
rumpdev_vnd              Present a regular file as a block device (/dev/vnd)
rumpdev_wscons           Workstation console support
rumpdev_opencrypto       OpenCrypto, incl. /dev/crypto
rumpdev_ubt              USB BlueTooth driver
rumpdev_ucom             USB serial driver
rumpdev_ugenhc           USB host controller using /dev/ugen
rumpdev_ulpt             USB printer driver
rumpdev_umass            USB mass storage driver
rumpdev_usb              USB support
rumpdev_pci              PCI bus support
rumpdev_pci_if_iwn       Intel wireless device driver
rumpdev_pci_if_pcn       PCnet Ethernet device driver
rumpdev_pci_if_wm        Intel GigE device driver
rumpdev_pci_usbhc        PCI USB host controller driversoso@gabi
~/Rump/rumprun/src-netbsd/sys/rump $
../../../obj-amd64-hw/rumptools/rumpmake rumpdescribe | grep -v "===>"
rump                     Rump kernel base
rumpdev                  Rump kernel device faction
rumpnet                  Rump kernel networking faction
rumpvfs                  Rump kernel file system faction
rumpdev_audio            Audio support (incl. /dev/audio and /dev/mixer)
rumpdev_bpf              Berkeley Packet Filter
rumpdev_cgd              Cryptographic disk driver (block device crypto layer)
rumpdev_disk             Disk-like device support (used e.g. by file systems)
rumpdev_dm               Device-mapper driver (for LVM)
rumpdev_drvctl           /dev/drvctl driver
rumpdev_fss              File system snapshot device
rumpdev_md               Memory disk device driver
rumpdev_netsmb           SMB protocol communicator (required by SMB/CIFS)
rumpdev_pad              Pseudo Audio Device
rumpdev_pud              Userspace character and block driver framework
rumpdev_putter           User/kernel protocol transporter (for puffs and pud)
rumpdev_raidframe        RAIDframe (software RAID)
rumpdev_rnd              /dev/{,u}random
rumpdev_scsipi           SCSI & ATAPI mid-layer
rumpdev_sysmon           System monitoring and power management
rumpdev_vnd              Present a regular file as a block device (/dev/vnd)
rumpdev_wscons           Workstation console support
rumpdev_opencrypto       OpenCrypto, incl. /dev/crypto
rumpdev_ubt              USB BlueTooth driver
rumpdev_ucom             USB serial driver
rumpdev_ugenhc           USB host controller using /dev/ugen
rumpdev_ulpt             USB printer driver
rumpdev_umass            USB mass storage driver
rumpdev_usb              USB support
rumpdev_pci              PCI bus support
rumpdev_pci_if_iwn       Intel wireless device driver
rumpdev_pci_if_pcn       PCnet Ethernet device driver
rumpdev_pci_if_wm        Intel GigE device driver
rumpdev_pci_usbhc        PCI USB host controller
driversrumpdev_pci_virtio       VirtIO bus support
rumpdev_virtio_if_vioif  VirtIO network interface driver
rumpdev_virtio_ld        VirtIO block device driver
rumpdev_virtio_viornd    VirtIO entropy driver
rumpdev_virtio_vioscsi   VirtIO SCSI driver
rumpdev_audio_ac97       AC97 audio driver
rumpdev_pci_auich        AC97 Intel Audio driver
rumpdev_pci_eap          Ensoniq AudioPCI driver
rumpdev_pci_hdaudio      HDaudio PCI attachment
rumpdev_hdaudio_hdafg    High Definition Audio (hdaudio) driver
rumpdev_miiphy           MII and PHY drivers (for networking)
rumpfs_cd9660            ISO9660
rumpfs_efs               SGI EFS
rumpfs_ext2fs            Linux Ext2
rumpfs_fdesc             /dev/fd pseudo file system
rumpfs_ffs               Berkeley Fast File System
rumpfs_hfs               Apple HFS+
rumpfs_kernfs            /kern fictional file system
rumpfs_lfs               Log-structured File System
rumpfs_mfs               Memory File System (in-memory FFS)
rumpfs_msdos             FAT
rumpfs_nfs               NFS client
rumpfs_nilfs             NILFS
rumpfs_ntfs              NTFS
rumpfs_null              Loopback file system
rumpfs_ptyfs             /dev/pts pseudo file system
rumpfs_smbfs             SMB/CIFS
rumpfs_syspuffs          puffs in-kernel driver
rumpfs_sysvbfs           System V boot file system
rumpfs_tmpfs             tmpfs (efficient in-memory file system)
rumpfs_udf               UDF
rumpfs_umap              uid/gid mapping layer
rumpfs_union             union file system (fan-out layer)
rumpfs_v7fs              Unix 7th edition file system
rumpfs_zfs               ZFS
rumpfs_nfsserver         NFS server
rumpvfs_fifofs           File system FIFO support
rumpvfs_layerfs          Layer file system support (used by other drivers)
rumpvfs_aio              POSIX asynchronous I/O system calls
rumpkern_crypto          Cryptographic routines
rumpkern_sysproxy        Remote system call support (rump kernel as a server)
rumpkern_tty             TTY/PTY support
rumpkern_z               Data compressionrumpkern_sys_cygwin
Cygwin system call translation
rumpkern_sys_linux       Linux system call translation
rumpkern_sys_sunos       SunOS/Solarisa system call translation
rumpkern_sljit           Stackless JIT compiler
rumpkern_solaris         Solaris compatibility layer (for ZFS)
rumpnet_agr              Link aggregation pseudo interface (L2 trunking)
rumpnet_bridge           Bridging for IEEE 802
rumpnet_net              Network interface and routing support
rumpnet_net80211         IEEE 802.11 (wireless LAN) support
rumpnet_netbt            BlueTooth (PF_BLUETOOTH)
rumpnet_netinet          IPv4 incl. TCP and UDP (PF_INET)
rumpnet_netinet6         IPv6 incl. TCP and UDP (PF_INET6)
rumpnet_gif              generic tunnel interface
rumpnet_netmpls          Multiprotocol Label Switching (PF_MPLS)
rumpnet_npf              NPF packet filter
rumpnet_local            Local domain sockets (PF_LOCAL/PF_UNIX)
rumpnet_pppoe            (no description)
rumpnet_shmif            Shared memory bus network interface
rumpnet_tap              /dev/tap virtual Ethernet interface
rumpnet_bpfjit           JIT compiler for Berkeley Packet Filter
rumpnet_virtif           Network interface which uses hypercalls for I/O
rumpnet_sockin           PF_INET/PF_INET6 via hypercalls
```