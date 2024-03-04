#
#  Copyright (c) 2020, The OpenThread Authors.
#  All rights reserved.
#
#  Redistribution and use in source and binary forms, with or without
#  modification, are permitted provided that the following conditions are met:
#  1. Redistributions of source code must retain the above copyright
#     notice, this list of conditions and the following disclaimer.
#  2. Redistributions in binary form must reproduce the above copyright
#     notice, this list of conditions and the following disclaimer in the
#     documentation and/or other materials provided with the distribution.
#  3. Neither the name of the copyright holder nor the
#     names of its contributors may be used to endorse or promote products
#     derived from this software without specific prior written permission.
#
#  THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
#  AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
#  IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
#  ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE
#  LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
#  CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
#  SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
#  INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
#  CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
#  ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
#  POSSIBILITY OF SUCH DAMAGE.
#
#

include $(TOPDIR)/rules.mk

PKG_NAME:=openthread-br
PKG_LICENSE:=BSD-3-Clause
PKG_LICENSE_FILES:=LICENSE
PKG_RELEASE:=1
PKG_VERSION:=1.0

PKG_OTBR_SOURCE_URL:=https://git.codelinaro.org/clo/qsdk/ot-br-posix.git
PKG_SOURCE_SUBDIR:=${PKG_NAME}-${PKG_VERSION}
PKG_SOURCE_VERSION:=32a77795339da1e6b38fe8f01ddcfa5768fc6577
PKG_SOURCE:=${PKG_NAME}-${PKG_SOURCE_VERSION}.tar.gz
PKG_SUBMODULE:=third_party/cJSON/repo third_party/http-parser/repo

CUR_DIR:=$(shell pwd)
CUR_MK:=$(filter-out Makefile,$(firstword $(MAKEFILE_LIST)))
OPENTHREAD_DIR:=third_party/openthread
OPENTHREAD_URL:=https://git.codelinaro.org/clo/qsdk/open-thread/openthread.git
OPENTHREAD_VERSION:=4e83caf42d8d3f30798523a53dfbad4ff15cfdc8

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/cmake.mk

CMAKE_SOURCE_DIR=$(LOCAL_SOURCE_DIR)
CMAKE_OPTIONS+= \
	-DBUILD_TESTING=OFF \
	-DCMAKE_INSTALL_PREFIX=/usr \
	-DOTBR_BORDER_AGENT=ON \
	-DOTBR_MDNS="mDNSResponder" \
	-DOT_READLINE=OFF \
	-DOTBR_OPENWRT=ON \
	-DOTBR_DNSSD_DISCOVERY_PROXY=ON \
	-DOTBR_SRP_ADVERTISING_PROXY=ON \
	-DOTBR_INFRA_IF_NAME=wlan0 \
	-DOTBR_BORDER_ROUTING=ON \
	-DOTBR_REST=ON \
	-DOTBR_BACKBONE_ROUTER=ON \
	-DOT_NAT64_TRANSLATOR=ON \
	-DOT_NAT64_BORDER_ROUTING=ON \
	-DOT_POSIX_NAT64_CIDR=192.168.255.0/24

define Package/openthread-br
	SECTION:=base
	CATEGORY:=Network
	TITLE:=OpenThread Border Router
	DEPENDS:=+libstdcpp +libjson-c +libubus +libblobmsg-json +libpthread +librt +mdnsd
endef

define Package/openthread-br/description
    A Thread border router for POSIX-based platforms.
endef

define Download_OTBR
  $(eval $(Download/Defaults))

  $(foreach dep,$(DOWNLOAD_RDEP),
      $(dep): $(DL_DIR)/$(PKG_SOURCE)
    	)

  download: $(DL_DIR)/$(PKG_SOURCE)

  $(DL_DIR)/$(PKG_SOURCE):
	git clone $(PKG_OTBR_SOURCE_URL) $(TMP_DIR)/dl/$(PKG_SOURCE_SUBDIR)
	cd $(TMP_DIR)/dl/$(PKG_SOURCE_SUBDIR) && git checkout $(PKG_SOURCE_VERSION)
	cd $(TMP_DIR)/dl/$(PKG_SOURCE_SUBDIR) && git submodule update --init --recursive $(PKG_SUBMODULE)
	cd $(TMP_DIR)/dl && $(call dl_pack,$(TMP_DIR)/dl/$(PKG_SOURCE),$(PKG_SOURCE_SUBDIR))
	mv $(TMP_DIR)/dl/$(PKG_SOURCE) $(DL_DIR)/
endef

$(eval $(call Download_OTBR, $(PKG_NAME)))

define Build/Prepare
	@echo CUR_DIR=$(CUR_DIR)
	@echo PKG_BUILD_DIR=$(PKG_BUILD_DIR)
	@echo PATCH_DIR=$(PATCH_DIR)
	@echo TMP_DIR=$(TMP_DIR)
	@echo OPENTHREAD_DIR=$(OPENTHREAD_DIR)
	$(call Build/Prepare/Default)
	if [ ! -f "$(DL_DIR)/openthread-$(OPENTHREAD_VERSION).tar.gz" ]; then \
		mkdir -p $(TMP_DIR)/dl && cd $(TMP_DIR)/dl && rm -rf ./openthread && \
		git clone $(OPENTHREAD_URL) && cd openthread && \
		git checkout -f $(OPENTHREAD_VERSION) && \
		patch -d $(TMP_DIR)/dl/openthread -p1 < $(CUR_DIR)/$(PATCH_DIR)/$(OPENTHREAD_DIR)/repo/0001-netlink-fix-compiling-issue-in-DeleteRoute.patch && \
		patch -d $(TMP_DIR)/dl/openthread -p1 < $(CUR_DIR)/$(PATCH_DIR)/$(OPENTHREAD_DIR)/repo/0002-posix-disable-backtrace-by-default.patch && \
		cd $(TMP_DIR)/dl && tar -czf openthread-$(OPENTHREAD_VERSION).tar.gz openthread && \
		mv openthread-$(OPENTHREAD_VERSION).tar.gz $(DL_DIR)/ &&  rm -rf $(TMP_DIR)/dl/openthreada; \
	fi
	cd $(PKG_BUILD_DIR)/$(OPENTHREAD_DIR) && rm -rf ./repo && \
	cp $(DL_DIR)/openthread-$(OPENTHREAD_VERSION).tar.gz ./ &&  \
	tar -xzf openthread-$(OPENTHREAD_VERSION).tar.gz && mv openthread repo
endef

define Package/openthread-br/install
	$(INSTALL_DIR) $(1)/usr/sbin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/sbin/otbr-agent $(1)/usr/sbin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/sbin/ot-ctl $(1)/usr/sbin

	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/etc/init.d/otbr-agent $(1)/etc/init.d

	$(INSTALL_DIR) $(1)/etc/otbr
	cp -a $(CUR_DIR)/files/script $(1)/etc/otbr/script
endef

$(eval $(call BuildPackage,openthread-br))

