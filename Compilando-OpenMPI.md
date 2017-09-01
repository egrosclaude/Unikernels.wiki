# Makefile

```
include ../Makefile.inc
UPSTREAM=https://www.open-mpi.org/software/ompi/v2.1/downloads/openmpi-2.1.1.tar.bz2
TARBALL=$(notdir $(UPSTREAM))
CC=$(RUMPRUN_CC)
CXX=$(RUMPRUN_CXX)
export CC CXX

all: bin/openmpi

bin/openmpi:	build/getsource
	mkdir -p build
	cd openmpi-2.1.1; \
		./configure \
			--prefix=$(shell pwd)/../build \
			--disable-mpi-fortran \
			--host=$(RUMPRUN_TOOLCHAIN_TUPLE); \
		$(MAKE)

build/getsource:	
	#wget $$UPSTREAM
	#tar xjf $(TARBALL)

```

## Resultado
```
  ...
  3609	Making all in mca/memory/patcher
  3610	make[3]: Entering directory '/data/home/oso/Rump/rumprun-packages/openMPI/openmpi-2.1.1/opal/mca/memory/patcher'
  3611	make[3]: Nothing to be done for 'all'.
  3612	make[3]: Leaving directory '/data/home/oso/Rump/rumprun-packages/openMPI/openmpi-2.1.1/opal/mca/memory/patcher'
  3613	Making all in .
  3614	make[3]: Entering directory '/data/home/oso/Rump/rumprun-packages/openMPI/openmpi-2.1.1/opal'
  3615	  CCLD     libopen-pal.la
.libs/libopen-pal.so.30.1: In function `intercept_mremap':
memory_patcher_component.c:(.text+0x7e0af): undefined reference to `syscall'
.libs/libopen-pal.so.30.1: In function `intercept_munmap':
memory_patcher_component.c:(.text+0x7e102): undefined reference to `syscall'
/home/oso/Rump/rumprun/./rumprun/rumprun-x86_64/lib/pseudolinkstubs.o: In function `_want_main':
/home/oso/Rump/rumprun/./obj-amd64-hw/pseudolinkstubs.c:6: undefined reference to `main'
collect2: error: ld returned 1 exit status
make[3]: *** [libopen-pal.la] Error 1
  3616	Makefile:2160: recipe for target 'libopen-pal.la' failed
  3617	make[3]: Leaving directory '/data/home/oso/Rump/rumprun-packages/openMPI/openmpi-2.1.1/opal'
make[2]: *** [all-recursive] Error 1
  3618	Makefile:2307: recipe for target 'all-recursive' failed
  3619	make[2]: Leaving directory '/data/home/oso/Rump/rumprun-packages/openMPI/openmpi-2.1.1/opal'
make[1]: *** [all-recursive] Error 1
  3620	Makefile:1806: recipe for target 'all-recursive' failed
  3621	make[1]: Leaving directory '/data/home/oso/Rump/rumprun-packages/openMPI/openmpi-2.1.1'
make: *** [bin/openmpi] Error 2
  3622	Makefile:14: recipe for target 'bin/openmpi' failed
oso@gabi ~/Rump/rumprun-packages/openMPI $ 
```
