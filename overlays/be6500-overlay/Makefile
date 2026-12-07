include $(TOPDIR)/rules.mk

PKG_NAME:=be6500-overlay
PKG_VERSION:=1
PKG_RELEASE:=1
PKG_LICENSE:=GPL-2.0-only

include $(INCLUDE_DIR)/package.mk

define Package/be6500-overlay
  SECTION:=base
  CATEGORY:=Base system
  TITLE:=JDCloud BE6500 persistent overlay setup
  DEPENDS:=+e2fsprogs +kmod-fs-ext4 +block-mount +uboot-envtools +parted
endef

define Package/be6500-overlay/description
 Create and format the community-verified be6500_overlay (mmcblk0p24)
 partition and pass fstools_overlay_name to the kernel cmdline, so that
 OpenWrt mounts a persistent ext4 overlay instead of a tmpfs overlay.
 Without this, /etc/config changes are lost on every reboot.
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
endef

define Build/Compile
endef

define Package/be6500-overlay/install
	$(INSTALL_DIR) $(1)/sbin
	$(INSTALL_BIN) ./files/be6500-overlay-prepare $(1)/sbin/be6500-overlay-prepare
	$(INSTALL_DIR) $(1)/lib/preinit
	$(INSTALL_BIN) ./files/85_be6500_overlay_check $(1)/lib/preinit/85_be6500_overlay_check
endef

$(eval $(call BuildPackage,be6500-overlay))
