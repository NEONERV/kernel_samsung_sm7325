#
# Makefile for Samsung kperfmon
#

FLAG=1

ifneq ($(CONFIG_KPERFMON), y)
FLAG=0
endif

ifneq ($(shell [ -e $(srctree)/include/linux/olog.pb.h ] && echo exist), exist)
$(shell cp -f $(srctree)/drivers/kperfmon/olog.pb.h $(srctree)/include/linux/)
endif

ifneq ($(shell [ -e $(srctree)/include/linux/olog.pb.h ] && echo exist), exist)
FLAG=0
endif

ifneq ($(shell [ -e $(srctree)/drivers/kperfmon/perflog.h ] && echo exist), exist)
FLAG=0
endif

ifeq ($(FLAG), 1)
ifneq ($(shell [ -e $(srctree)/include/linux/ologk.h ] && echo exist), exist)
$(shell cp -f $(srctree)/drivers/kperfmon/ologk.h $(srctree)/include/linux/)
endif
ifeq ($(CONFIG_KPERFMON_BUILD), y)
	obj-y		+= kperfmon.o
else
	obj-m		+= kperfmon.o
endif
endif
