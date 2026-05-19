#
# Copyright (C) 2006-2009 OpenWrt.org
#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk
include $(INCLUDE_DIR)/kernel.mk

PKG_NAME:=ixgbe-patched
PKG_RELEASE:=636

include $(INCLUDE_DIR)/package.mk

define KernelPackage/ixgbe-patched
  SECTION:=kernel
  CATEGORY:=Kernel modules
  SUBMENU:=Other modules
  TITLE:=Patched ixgbe Kernel Module
  DEPENDS:=@PCI_SUPPORT +kmod-mdio +kmod-ptp +kmod-hwmon-core +kmod-libphy +kmod-mdio-devres +!LINUX_6_12:kmod-libie-fwlog
  KCONFIG:=CONFIG_IXGBE \
    CONFIG_IXGBE_HWMON=y \
    CONFIG_IXGBE_DCA=n \
    CONFIG_IXGBE_DCB=y
  FILES:=$(PKG_BUILD_DIR)/ixgbe.ko
  AUTOLOAD:=$(call AutoLoad,32,ixgbe,1)
  MODPARAMS.ixgbe:=allow_unsupported_sfp=1,1,1,1
endef

define KernelPackage/ixgbe-patched/description
  Enables using any SFP with the ixgbe driver
endef

define Build/Compile
	$(KERNEL_MAKE) \
		M="$(PKG_BUILD_DIR)" \
		ccflags-y="$(EXTRA_CFLAGS)" \
		KSRC="$(LINUX_DIR)" \
		$(EXTRA_KCONFIG) \
		modules
endef

$(eval $(call KernelPackage,ixgbe-patched))
