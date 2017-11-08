
    include ../Makefile.inc
    UPSTREAM=https://www.open-mpi.org/software/ompi/v2.1/downloads/openmpi-3.0.0.tar.bz2
    TARBALL=$(notdir $(UPSTREAM))
    EXTS=.tar .tar.bz2 .tar.gz .tgz
    SRCDIR=$(patsubst $(EXTS),,$(TARBALL))
    #$(error $(SRCDIR))
    CC=$(RUMPRUN_CC)
    CXX=$(RUMPRUN_CXX)
    export CC CXX
    
		#	--enable-script-wrapper-compilers 
		#	--without-orte \
			# --disable-mpi-ext=affinity \
			# --disable-dlopen \
			# --disable-oshmem-fortran \
			###--prefix=$(shell pwd)/../build \
			#CFLAGS=-DHAVE_SYS_SYSCALL_H \
	    
    all: bin/openmpi
    
    bin/openmpi:	build/getsource
	cd openmpi-3.0.0; \
		./configure \
			--enable-static \
			--disable-shared \
			--disable-oshmem \
			--disable-mpi-fortran \
			--disable-mpi-java \
			--disable-dlopen \
		        --without-cuda \
			--enable-mca-static= \
			--host=$(RUMPRUN_TOOLCHAIN_TUPLE) \
			--prefix=/home/oso/Rump/rumprun-packages/openMPI/local \
			LDFLAGS="-static -static-libgcc -L${RUMPRUN_PKGS_DIR}/lib -lc"; \
		$(MAKE)
    build/getsource:	
	#wget $$UPSTREAM
    #	tar xjf $(TARBALL)
    
    
    .PHONY: clean
    clean: clean/sources clean/build
    
    clean/sources:
	rm -rf openmpi-3.0.0
	
    clean/build:
	rm -rf build
