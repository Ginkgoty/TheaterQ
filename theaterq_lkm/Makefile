# See https://docs.kernel.org/kbuild/makefiles.html

KDIR := /lib/modules/$(shell uname -r)/build
PWD := $(shell pwd)

EXTRA_CFLAGS = -I$(PWD)/include -Werror
obj-m += sch_theaterq.o
ccflags-y += -I$(PWD)/include
# Kernels before 5.18 build with -std=gnu89; this module uses C99/C11
# declarations (5.18 and later build with -std=gnu11 anyway).
ccflags-y += -std=gnu11 -Wno-declaration-after-statement

.PHONY: clean

all: sch_theaterq.c include/uapi/linux/pkt_sch_theaterq.h
	make -C $(KDIR) M=$(PWD) modules

clean:
	make -C $(KDIR) M=$(PWD) clean
