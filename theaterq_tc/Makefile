IPR2 := ./iproute2
IPR2_TC := $(IPR2)/tc
IPR2_UAPI := $(IPR2)/include/uapi/linux
TC_LIB := ./tclib

.PHONY: clean plugin

all: q_theaterq.c
	cp -v q_theaterq.c $(IPR2_TC)/.
	cp -v ../theaterq_lkm/include/uapi/linux/pkt_sch_theaterq.h $(IPR2_UAPI)/.
	make -C $(IPR2) -j$(nproc --ignore 1) TCSO=q_theaterq.so all
	mkdir -p $(TC_LIB)
	cp $(IPR2_TC)/q_theaterq.so $(TC_LIB)/.

clean:
	make -C $(IPR2) clean
	rm -vf $(IPR2_TC)/q_theaterq.c
	rm -vf $(IPR2_UAPI)/pkt_sch_theaterq.h
	rm -vrf $(TC_LIB)

# Build only the plugin, for the iproute2 release the system's tc comes from
# (its plugin ABI must match). Older releases (before 6.x) pass a non-const
# qdisc_util, e.g. for Ubuntu 22.04 (iproute2 5.15):
#   git -C iproute2 worktree add ../iproute2-v5.15.0 v5.15.0
#   make plugin IPR2_PLUGIN=./iproute2-v5.15.0 QU_CONST=
IPR2_PLUGIN ?= $(IPR2)
QU_CONST ?= const
plugin: q_theaterq.c ../theaterq_lkm/include/uapi/linux/pkt_sch_theaterq.h
	mkdir -p $(TC_LIB)
	$(CC) -O2 -Wall -fPIC -shared -D_GNU_SOURCE -DTHEATERQ_QU_CONST=$(QU_CONST) \
		-I../theaterq_lkm/include -I$(IPR2_PLUGIN)/include \
		-I$(IPR2_PLUGIN)/include/uapi -I$(IPR2_PLUGIN)/tc \
		-o $(TC_LIB)/q_theaterq.so q_theaterq.c
