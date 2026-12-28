# Copyright (C) 2007-2026 OpenWrt.org
#
# SPDX-License-Identifier: GPL-2.0-only

include $(TOPDIR)/rules.mk

PKG_NAME:=protobuf-compat
PKG_REAL_VERSION:=38.0-rc1
PKG_VERSION:=$(subst -rc,_rc,$(PKG_REAL_VERSION))
PKG_RELEASE:=1

PKG_SOURCE:=protobuf-$(PKG_REAL_VERSION).tar.gz
PKG_SOURCE_URL:=https://github.com/protocolbuffers/protobuf/releases/download/v$(PKG_REAL_VERSION)
PKG_HASH:=fdd3cf66ac868b82c354c3390653b55b07a220fdf8d4cbde0f902b25a94e7616

PKG_MAINTAINER:=Alexandru Ardelean <ardeleanalex@gmail.com>
PKG_LICENSE:=BSD-3-Clause
PKG_LICENSE_FILES:=LICENSE
PKG_CPE_ID:=cpe:/a:google:protobuf

PKG_BUILD_DEPENDS:=abseil-cpp/host

HOST_BUILD_DIR:=$(BUILD_DIR_HOST)/protobuf-compat-$(PKG_REAL_VERSION)
PKG_BUILD_DIR:=$(BUILD_DIR)/protobuf-compat-$(PKG_REAL_VERSION)

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/host-build.mk
include $(INCLUDE_DIR)/cmake.mk

PKG_UNPACK:=$(TAR) -C $(PKG_BUILD_DIR) --strip-components=1 -xzf $(DL_DIR)/$(PKG_SOURCE)
HOST_UNPACK:=$(TAR) -C $(HOST_BUILD_DIR) --strip-components=1 -xzf $(DL_DIR)/$(PKG_SOURCE)

define Package/protobuf-compat/Default
  SECTION:=libs
  CATEGORY:=Libraries
  TITLE:=A structured data encoding library (compat version)
  URL:=https://github.com/google/protobuf
  DEPENDS:=+zlib +libpthread +libatomic +libstdcpp +abseil-cpp
endef

define Package/protobuf-compat
  $(call Package/protobuf-compat/Default)
  DEPENDS+=+protobuf-compat-lite
  CONFLICTS:=protobuf
endef

define Package/protobuf-compat-lite
  $(call Package/protobuf-compat/Default)
  CONFLICTS:=protobuf-lite libutf8-range
endef

define Package/protobuf-compat/description/Default
  Protocol Buffers are a way of encoding structured data in an efficient
  yet extensible format. Google uses Protocol Buffers for almost all of its
  internal RPC protocols and file formats.
endef

define Package/protobuf-compat/description
  $(call Package/protobuf-compat/description/Default)

  This package provides the libprotoc, libprotobuf, and libprotobuf-lite
  libraries. For a much smaller protobuf package, see
  "protobuf-compat-lite".
endef

define Package/protobuf-compat-lite/description
 $(call Package/protobuf-compat/description/Default)

 This package provides the libprotobuf-lite library.
endef

# Install development files into protobuf-compat subdirectories so that they
# do not overwrite the normal protobuf package in the host and target staging
# directories.
CMAKE_HOST_OPTIONS += \
	-Dprotobuf_BUILD_PROTOC_BINARIES=ON \
	-Dprotobuf_BUILD_TESTS=OFF \
	-DBUILD_SHARED_LIBS=OFF \
	-Dprotobuf_ABSL_PROVIDER=package \
	-DCMAKE_INSTALL_INCLUDEDIR=usr/protobuf-compat/include \
	-DCMAKE_INSTALL_LIBDIR=usr/protobuf-compat/lib \
	-DCMAKE_INSTALL_BINDIR=usr/protobuf-compat/bin

CMAKE_OPTIONS += \
	-Dprotobuf_BUILD_PROTOC_BINARIES=ON \
	-Dprotobuf_BUILD_TESTS=OFF \
	-Dprotobuf_WITH_ZLIB=ON \
	-DBUILD_SHARED_LIBS=ON \
	-Dprotobuf_ABSL_PROVIDER=package \
	-DCMAKE_INSTALL_PREFIX=/usr/protobuf-compat \
	-DCMAKE_PREFIX_PATH=$(STAGING_DIR)/usr

TARGET_LDFLAGS += -latomic

define Host/Install
	$(call Host/Install/Default)
	$(INSTALL_DIR) $(STAGING_DIR_HOSTPKG)/bin
	$(LN) ../usr/protobuf-compat/bin/protoc $(STAGING_DIR_HOSTPKG)/bin/protoc-compat
endef

define Build/InstallDev
	$(call Build/InstallDev/cmake,$(1))
	$(SED) 's,/usr/protobuf-compat/include,$$$${prefix}/protobuf-compat/include,g' $(1)/usr/protobuf-compat/lib/pkgconfig/protobuf.pc
	$(SED) 's,/usr/protobuf-compat/lib,$$$${exec_prefix}/protobuf-compat/lib,g' $(1)/usr/protobuf-compat/lib/pkgconfig/protobuf.pc
	$(SED) 's,/usr/protobuf-compat/include,$$$${prefix}/protobuf-compat/include,g' $(1)/usr/protobuf-compat/lib/pkgconfig/protobuf-lite.pc
	$(SED) 's,/usr/protobuf-compat/lib,$$$${exec_prefix}/protobuf-compat/lib,g' $(1)/usr/protobuf-compat/lib/pkgconfig/protobuf-lite.pc
	$(SED) 's,/usr/protobuf-compat/include,$$$${prefix}/protobuf-compat/include,g' $(1)/usr/protobuf-compat/lib/pkgconfig/utf8_range.pc
	$(SED) 's,/usr/protobuf-compat/lib,$$$${exec_prefix}/protobuf-compat/lib,g' $(1)/usr/protobuf-compat/lib/pkgconfig/utf8_range.pc
	$(SED) 's,/usr/protobuf-compat/include,$$$${prefix}/protobuf-compat/include,g' $(1)/usr/protobuf-compat/lib/pkgconfig/upb.pc
	$(SED) 's,/usr/protobuf-compat/lib,$$$${exec_prefix}/protobuf-compat/lib,g' $(1)/usr/protobuf-compat/lib/pkgconfig/upb.pc
endef

define Package/protobuf-compat-lite/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/protobuf-compat/lib/libprotobuf-lite.so.* $(1)/usr/lib/
	$(CP) $(PKG_INSTALL_DIR)/usr/protobuf-compat/lib/libutf8_range.so.* $(1)/usr/lib/
	$(CP) $(PKG_INSTALL_DIR)/usr/protobuf-compat/lib/libutf8_validity.so.* $(1)/usr/lib/
endef

define Package/protobuf-compat/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/protobuf-compat/lib/libprotobuf.so.* $(1)/usr/lib/
	$(CP) $(PKG_INSTALL_DIR)/usr/protobuf-compat/lib/libprotoc.so.* $(1)/usr/lib/
endef

$(eval $(call BuildPackage,protobuf-compat))
$(eval $(call BuildPackage,protobuf-compat-lite))
$(eval $(call HostBuild))
