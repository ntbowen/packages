include $(TOPDIR)/rules.mk

PKG_NAME:=inotify-tools
PKG_VERSION:=4.26.318
PKG_HASH:=9e0e05e3eb902dd85554f92d6b83d6ff8b75f51eff8cbbf85823254f5ce07e90
PKG_RELEASE:=2

PKG_SOURCE_URL:=https://codeload.github.com/rvoicilas/inotify-tools/tar.gz/$(PKG_VERSION)?
PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz

PKG_MAINTAINER:=Daniel Golle <daniel@makrotopia.org>
PKG_LICENSE:=GPLv2
PKG_LICENSE_FILES:=COPYING

PKG_BUILD_DEPENDS:=rust/host
PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk
include ../../lang/rust/rust-package.mk

# inotify-tools 4.26+ is a Rust workspace (the C library is a cdylib/staticlib
# reimplementation, the tools are rust bins). The upstream hybrid Makefile
# drives cargo, generates the syscall headers with the cross compiler and
# installs with the historical autotools layout, so build through it with
# the OpenWrt rust cross environment instead of cargo-installing a bin crate.
define Build/Compile
	+$(CARGO_PKG_VARS) \
		$(MAKE) $(PKG_JOBS) -C $(PKG_BUILD_DIR) \
		TARGET=$(RUSTC_TARGET_ARCH) \
		VERSION=$(PKG_VERSION) \
		CC="$(TARGET_CC_NOCACHE)" \
		CFLAGS="$(TARGET_CFLAGS)" \
		CARGOFLAGS="--locked" \
		ENABLE_STATIC=0 \
		all
	+$(CARGO_PKG_VARS) \
		$(MAKE) -C $(PKG_BUILD_DIR) \
		TARGET=$(RUSTC_TARGET_ARCH) \
		VERSION=$(PKG_VERSION) \
		CC="$(TARGET_CC_NOCACHE)" \
		ENABLE_STATIC=0 \
		DESTDIR=$(PKG_INSTALL_DIR) \
		prefix=/usr \
		libdir=/usr/lib \
		install
endef

define Package/inotify-tools/Default
  URL:=https://github.com/rvoicilas/inotify-tools/wiki
endef

define Package/libinotifytools
  $(call Package/inotify-tools/Default)
  SECTION:=libs
  CATEGORY:=Libraries
  TITLE=libinotifytools
endef

define Package/inotifywait
  $(call Package/inotify-tools/Default)
  SECTION:=utils
  CATEGORY:=Utilities
  DEPENDS:=+libinotifytools
  TITLE=inotifywait tool
endef

define Package/inotifywatch
  $(call Package/inotify-tools/Default)
  SECTION:=utils
  CATEGORY:=Utilities
  DEPENDS:=+libinotifytools
  TITLE=inotifywatch tool
endef

define Package/inotify-tools/description
inotify-tools is a C library and a set of command-line programs for
Linux providing a simple interface to inotify. These programs can be
used to monitor and act upon filesystem events. A more detailed
description of the programs is further down the page. The programs are
written in C and have no dependencies other than a Linux kernel
supporting inotify.
endef

define Package/inotifywait/description
  $(call Package/inotify-tools/description)

  This package provides the inotifywait tool.
endef

define Package/inotifywatch/description
  $(call Package/inotify-tools/description)

  This package provides the inotifywatch tool.
endef

define Package/libinotifytools/description
  $(call Package/inotify-tools/description)

  This package provides the libinotifytools shared library.
endef

define Package/inotifywait/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/bin/inotifywait $(1)/usr/bin/
endef

define Package/inotifywatch/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/bin/inotifywatch $(1)/usr/bin/
endef

define Package/libinotifytools/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/*.so* $(1)/usr/lib/
endef

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include/inotifytools
	$(INSTALL_DATA) $(PKG_INSTALL_DIR)/usr/include/inotifytools/* $(1)/usr/include/inotifytools/
	$(INSTALL_DIR) $(1)/usr/lib/
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/*.so* $(1)/usr/lib/
endef

$(eval $(call BuildPackage,libinotifytools))
$(eval $(call BuildPackage,inotifywait))
$(eval $(call BuildPackage,inotifywatch))
