################################################################################
#
#	Create autowap Debian package
#
#	24 November, 2023 - E M Thornber
#	Created
#
#	11 October, 2024 - E M Thornber
#	Streamlined targets
#
#	28 December, 2024 - E M Thornber
#	Corrected destination of build log files
#
#   22 November, 2025 - E M Thornber
#   Updated package file name to contain just distribution and architecture
#
#	26 December, 2026 - E M Thornber
#	Added support for specifying the OS release number
#
#	EVs required
#	ODIR - where to place the .deb file
#	PKGNAME - package name
#	RELEASE - PiOS release number
#	SDIR - current source directory
#	VERS - package version
#
#	Working directory is assumed to be ${CMAKE_CURRENT_SOURCE_DIR}
################################################################################

ARCH := all
EPM := $(shell which epm)
CODENAME := $(shell lsb_release -sc)
PKGDEFN := $(SDIR)/pkg/$(PKGNAME).epm
RELEASE := $(shell lsb_release -sr 2>/dev/null)
RM=/usr/bin/rm -f
TS=`date "+%y%m%d-%H%M"`
CFG_BASE=./config

all: pkgs

pkgs: portable deb

deb portable:
	sudo $(RM) $(ODIR)/$@-*.log
	if [ ${RELEASE} == 12]; then \
		echo "Building $@ package for ${CODENAME}-${ARCH} release ${RELEASE}"; \
		unset RELEASE; \
	else \
		echo "Building $@ package for ${CODENAME}-${ARCH}"; \
	fi
	sudo $(EPM) -a $(ARCH) -f $@ -m $(CODENAME)-$(ARCH) -vv --output-dir $(ODIR) \
	release=$(RELEASE) srcdir=$(SDIR) version=$(VERS) $(PKGNAME) $(PKGDEFN) 2>&1 |
	tee $(ODIR)/$@-$(TS).log
