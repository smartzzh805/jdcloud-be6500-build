include $(TOPDIR)/rules.mk

PKG_NAME:=be6500-overlay
PKG_VERSION:=2
PKG_RELEASE:=1
PKG_LICENSE:=GPL-2.0-only

include $(INCLUDE_DIR)/package.mk

define Package/be6500-overlay
  SECTION:=base
  CATEGORY:=Base system
  TITLE:=JDCloud BE6500 persistent overlay repair tool
  DEPENDS:=+e2fsprogs +kmod-fs-ext4 +losetup
endef

define Package/be6500-overlay/description
 Repair tool for the writable overlay of the RE-CS-06.

 fstools does NOT use a separate rootfs_data partition on this board.  The
 rootdisk driver takes the squashfs superblock of the rootfs partition,
 rounds bytes_used up to 64 KiB and exposes the rest of the very same
 partition as a loop device, which becomes the writable overlay.

 When that area is still empty fstools formats it, and its rule is
   use_f2fs():  free space > 100 MiB  ->  mkfs.f2fs,  else mkfs.ext4
 The RE-CS-06 rootfs partition is 243 MiB with a ~39 MiB squashfs, so
 ~204 MiB are left and fstools asks for mkfs.f2fs.  An image that does not
 ship f2fs-tools therefore fails the format, fstools logs "no usable
 overlay filesystem found, using tmpfs overlay" and every /etc/config
 change is silently lost on the next reboot.

 This package ships /sbin/be6500-overlay-fix, which locates that overlay
 area the same way fstools does and creates the filesystem there, plus a
 first-boot safety net that does the same automatically.
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
endef

define Build/Compile
endef

define Package/be6500-overlay/install
	$(INSTALL_DIR) $(1)/sbin $(1)/etc/uci-defaults
	$(INSTALL_BIN) ./files/be6500-overlay-fix $(1)/sbin/be6500-overlay-fix
	$(INSTALL_BIN) ./files/99-be6500-overlay $(1)/etc/uci-defaults/99-be6500-overlay
endef

$(eval $(call BuildPackage,be6500-overlay))
