# SPDX-License-Identifier: GPL-2.0-or-later

include $(TOPDIR)/rules.mk

PKG_NAME:=ath6k-ar6003-firmware
PKG_VERSION:=4
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/digidotcom/atheros.git
PKG_SOURCE_VERSION:=9b0b4e474bca44106f2ffa3e1c4bea21519da9a6
PKG_MIRROR_HASH:=2f22ccbf22ba1280d2e689e3f9da3b8ea25320829f824b798dda8f13abab206f

PKG_MAINTAINER:=Tomasz Maciej Nowak <tmn505@gmail.com>
PKG_LICENSE_FILES:=COPYRIGHT

include $(INCLUDE_DIR)/package.mk

define Package/ath6k-ar6003-firmware
  SECTION:=firmware
  CATEGORY:=Firmware
  TITLE:=AR6003 hw 2.1.1 API 4 firmware
  URL:=https://github.com/digidotcom/atheros
  CONFLICTS:=ath6k-firmware
endef

define Package/ath6k-ar6003-firmware/description
  Firmware (API 4) for Qualcomm/Atheros AR6003 hw 2.1.1 SDIO WiFi ICs
endef

define Build/Compile
	true
endef

define Package/ath6k-ar6003-firmware/install
	$(INSTALL_DIR) $(1)/lib/firmware/ath6k/AR6003/hw2.1.1
	$(INSTALL_DATA) \
		$(PKG_BUILD_DIR)/Firmware_Package/target/AR6003/hw2.1.1/fw_tablet_dongle/athtcmd_ram.bin \
		$(PKG_BUILD_DIR)/Firmware_Package/target/AR6003/hw2.1.1/fw_tablet_dongle/athwlan.bin \
		$(PKG_BUILD_DIR)/Firmware_Package/target/AR6003/hw2.1.1/fw_tablet_dongle/fw-4.bin \
		$(PKG_BUILD_DIR)/Firmware_Package/target/AR6003/hw2.1.1/fw_tablet_dongle/utf.bin \
		$(1)/lib/firmware/ath6k/AR6003/hw2.1.1
endef

$(eval $(call BuildPackage,ath6k-ar6003-firmware))
