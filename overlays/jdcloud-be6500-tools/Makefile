include $(TOPDIR)/rules.mk

PKG_NAME:=jdcloud-be6500-tools
PKG_VERSION:=1
PKG_RELEASE:=1
PKG_LICENSE:=GPL-2.0-only

include $(INCLUDE_DIR)/package.mk

define Package/jdcloud-be6500-tools
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=JDCloud BE6500 (RE-CS-06) diagnostics
  DEPENDS:=+ath12k-firmware-ipq5332-ddwrt
endef

define Package/jdcloud-be6500-tools/description
 Diagnostic helper for the JDCloud BE6500 (RE-CS-06): prints the ath12k
 radio state (module, firmware load messages, board data, interfaces).
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
endef

define Build/Compile
endef

define Package/jdcloud-be6500-tools/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) ./files/wlan-check $(1)/usr/bin/wlan-check
endef

$(eval $(call BuildPackage,jdcloud-be6500-tools))
