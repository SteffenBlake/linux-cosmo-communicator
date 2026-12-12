# SPDX-License-Identifier: GPL-2.0-only
ifneq ($(filter y m,$(CONFIG_MTK_COMBO)),)
required_sources := connectivity/common/Makefile connectivity/wlan/core/gen3/Kbuild \
	connectivity/wlan/adaptor/Kbuild
$(foreach source,$(required_sources), \
  $(if $(wildcard $(srctree)/drivers/misc/mediatek/$(source)),, \
    $(error Missing radio source: drivers/misc/mediatek/$(source); initialize kernel submodules)))
endif

platform_sources := $(srctree)/vendor/mediatek-platform/drivers/misc/mediatek
ifneq ($(filter y m,$(CONFIG_MTK_COMBO)),)
ifeq ($(wildcard $(platform_sources)/connectivity/common/connectivity_build_in_adapter.h),)
$(error Missing MediaTek platform source; initialize kernel submodules)
endif
endif

subdir-ccflags-y += -I$(platform_sources)/btif/common/inc
subdir-ccflags-y += -I$(platform_sources)/connectivity/common
subdir-ccflags-y += -I$(platform_sources)/include/mt-plat
subdir-ccflags-y += -I$(platform_sources)/include/mt-plat/mt6771/include
subdir-ccflags-y += -I$(platform_sources)/include/mt-plat/mt6771/include/mach
subdir-ccflags-y += -I$(platform_sources)/base/power/include
subdir-ccflags-y += -I$(platform_sources)/base/power/include/clkbuf_v1
subdir-ccflags-y += -I$(platform_sources)/base/power/include/clkbuf_v1/mt6771
subdir-ccflags-y += -I$(src)/connectivity/common/common_main/include
subdir-ccflags-y += -I$(src)/connectivity/common/common_main/linux/include

export CONNAC_VER := 1_0
export MODULE_NAME := wmt_chrdev_wifi
export AUTOCONF_H := $(objtree)/include/generated/autoconf.h
export MTK_PLATFORM := mt6771
export MTK_CONSYS_ADIE := MT6631
export TARGET_BUILD_VARIANT := user

obj-$(CONFIG_MTK_COMBO) += connectivity/common/
obj-$(CONFIG_MTK_COMBO) += connectivity/wlan/core/gen3/
obj-$(CONFIG_MTK_COMBO) += connectivity/wlan/adaptor/
