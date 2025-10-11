ifeq ($(CONFIG_ARCH_SUN),y)
dtbo-y += sun-ese-mtp.dtbo
dtbo-y += sun-ese-rcm-v8.dtbo
dtbo-y += sun-ese-rcm.dtbo
dtbo-y += sun-ese-mtp-kiwi-v8.dtbo
dtbo-y += sun-ese-cdp-kiwi-v8.dtbo
dtbo-y += sun-ese-atp.dtbo
dtbo-y += sun-ese-qrd-sku1.dtbo
dtbo-y += sun-ese-qrd-sku1-v8.dtbo
dtbo-y += sun-ese-qrd-sku2-v8.dtbo
dtbo-y += sun-ese-cdp.dtbo
dtbo-y += sun-ese-qrd.dtbo
dtbo-y += sun-v2-ese-mtp.dtbo
dtbo-y += sun-v2-ese-cdp.dtbo
dtbo-y += sun-v2-ese-qrd.dtbo
endif

ifeq ($(CONFIG_ARCH_ALOR),y)
dtbo-y += alor-ese.dtbo
endif

ifeq ($(CONFIG_MMI_DEVICE_DTBS),y)

dtbo-$(CONFIG_VANTG_DTB) += canoe-ese-vantg-evb.dtbo
dtbo-$(CONFIG_BLANC_DTB) += alor-ese-blanc-evb.dtbo
dtbo-$(CONFIG_VANTAGE_DTB) += alor-ese-vantage-dvt1b.dtbo
dtbo-$(CONFIG_AVR_DTB) += alor-ese-avr-evb.dtbo

else
ifeq ($(CONFIG_ARCH_CANOE),y)
dtbo-y += canoe-ese.dtbo
endif
endif  #end of CONFIG_MMI_DEVICE_DTBS

ifeq ($(CONFIG_ARCH_CHORA),y)
dtbo-y += chora-ese.dtbo
endif

ifeq ($(CONFIG_ARCH_VIENNA),y)
dtbo-y += vienna-ese.dtbo
endif

ifeq ($(CONFIG_ARCH_MALABAR),y)
dtbo-y += malabar-ese.dtbo
endif

always-y	:= $(dtb-y) $(dtbo-y)
subdir-y	:= $(dts-dirs)
clean-files	:= *.dtb *.dtbo
