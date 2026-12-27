#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=efivar
PKG_VERSION:=40.rc1
PKG_RELEASE:=4

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/rhboot/efivar/tar.gz/$(PKG_VERSION)?
PKG_HASH:=afe592ae141162f93f24e328b6959fb7d42d3b991c839946ef3508308254e105

PKG_LICENSE:=LGPL-2.1-only
PKG_LICENSE_FILES:=COPYING
PKG_MAINTAINER:=Oskari Rauta <oskari.rauta@gmail.com>

PKG_BUILD_FLAGS:=no-mold
PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk

define Package/efivar
  SECTION:=libs
  CATEGORY:=Libraries
  TITLE:=Tools and libraries to work with EFI variables
  DEPENDS:=@(TARGET_x86_64||TARGET_armsr_armv8)
  URL:=https://github.com/rhboot/efibootmgr
endef

define Package/efivar/description
  Tools and libraries to work with EFI variables
endef

MAKE_VARS += \
	ERRORS= \
	HOSTCC="$(HOSTCC)" \
	HOST_CFLAGS="$(HOST_CFLAGS)" \
	HOST_LDFLAGS="$(HOST_LDFLAGS)" \
	LIBDIR="/usr/lib"

define Build/Compile
	$(MAKE) $(PKG_JOBS) -C $(PKG_BUILD_DIR) SUBDIRS=src CROSS_COMPILE=$(TARGET_CROSS)
	$(MAKE) $(PKG_JOBS) -C $(PKG_BUILD_DIR) SUBDIRS=src install DESTDIR=$(PKG_INSTALL_DIR) LIBDIR=/usr/lib CROSS_COMPILE=$(TARGET_CROSS)
endef

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libefiboot.so* $(1)/usr/lib/
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libefisec.so* $(1)/usr/lib/
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libefivar.so* $(1)/usr/lib/

	$(INSTALL_DIR) $(1)/usr/include/efivar
	$(CP) $(PKG_INSTALL_DIR)/usr/include/efivar/*.h $(1)/usr/include/efivar/
	$(INSTALL_DIR) $(1)/usr/lib/pkgconfig/
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/pkgconfig/*.pc $(1)/usr/lib/pkgconfig/
endef

define Package/efivar/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/bin/efisecdb $(1)/usr/bin/
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/bin/efivar $(1)/usr/bin/

	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libefiboot.so* $(1)/usr/lib/
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libefisec.so* $(1)/usr/lib/
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libefivar.so* $(1)/usr/lib/
endef

$(eval $(call BuildPackage,efivar))
