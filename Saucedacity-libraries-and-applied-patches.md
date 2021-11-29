The following libraries listed are used in Saucedacity with the following applied patches. This information is taken from `lib-src/audacity-patches.txt`.

This page is a work in progress. There might be some errors

# (lib)expat
**Version**: 2.1.0
**Needs updating**: yes
**Patches**: None

# libflac
**Version**: 1.3.1
**Needs updating**: yes
** Patches**:
* mac-asm-fixes.patch: Fixes build on macOS 10.4 (Intel) by creating an object format fro Mach-O.
  * We might be able to get rid of this depending on the age, but we're unable to test this.
* add-maintainer-mode.patch: Disable autotools rebuilds
* bypass-constraint-problem.patch: Gets around problems with older GCC versions.
  * This shouldn't be necessary anymore
