# SPDX-License-Identifier: GPL-2.0-only

include $(TOPDIR)/rules.mk
include $(INCLUDE_DIR)/kernel.mk

PKG_NAME:=phy-mediatek-2p5g
PKG_RELEASE:=1

PKG_LICENSE:=GPL-2.0-only
PKG_MAINTAINER:=OpenWrt Developers Team <openwrt-devel@lists.openwrt.org>

include $(INCLUDE_DIR)/package.mk

define KernelPackage/phy-mediatek-2p5g
  SUBMENU:=Network Devices
  TITLE:=MediaTek 2.5G Ethernet PHY
  DEPENDS:=@TARGET_mediatek_filogic +kmod-libphy
  KCONFIG:=CONFIG_MEDIATEK_2P5GE_PHY
  FILES:=$(LINUX_DIR)/drivers/net/phy/mediatek/mtk-2p5ge.ko
  AUTOLOAD:=$(call AutoLoad,18,mtk-2p5ge,1)
endef

define KernelPackage/phy-mediatek-2p5g/description
  Kernel modules for 2.5G Ethernet PHY built into the MediaTek MT7988
  and MT7987 SoCs.
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
endef

define Build/Compile
	touch $(PKG_BUILD_DIR)/Module.symvers.tmp
endef

$(eval $(call KernelPackage,phy-mediatek-2p5g))
