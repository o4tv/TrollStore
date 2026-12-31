TARGET := iphone:clang:16.5:14.0
INSTALL_TARGET_PROCESSES = TrollStoreLite
ARCHS = arm64

include $(THEOS)/makefiles/common.mk

APPLICATION_NAME = TrollStoreLite

TrollStoreLite_FILES = $(wildcard ../TrollStore/*.m) $(wildcard ../Shared/*.m)
TrollStoreLite_FRAMEWORKS = UIKit CoreGraphics CoreServices CoreTelephony
TrollStoreLite_PRIVATE_FRAMEWORKS = Preferences MobileIcons MobileContainerManager
TrollStoreLite_LIBRARIES = archive
LIBARCHIVE_INCLUDE ?= $(shell command -v brew >/dev/null && brew --prefix libarchive)/include
TrollStoreLite_CFLAGS = -fobjc-arc -I../Shared -DTROLLSTORE_LITE
ifneq ($(wildcard $(LIBARCHIVE_INCLUDE)/archive.h),)
TrollStoreLite_CFLAGS += -I$(LIBARCHIVE_INCLUDE)
endif
TrollStoreLite_CODESIGN_FLAGS = -Icom.opa334.TrollStoreLite -Cadhoc -Sentitlements.plist

include $(THEOS_MAKE_PATH)/application.mk
