Saucedacity/Tenacity 1.3 is a planned future release succeeding Saucedacity 1.2. It is planned for this release to be the first under the name "Tenacity". The release agenda is below.

# Release Agenda
## New
**From Audacity**:
* Clip titles (**in progress**; text rendering works)
* Context menus in the track area and for clips (**ready for merge**)

**From Tenacity**:
* New themes and cursors (**already done**)
* Dynamic compressor (**already done**)
* Translations (**planned**)
* Major build system changes (merging Tenacity's build system; **in progress**)

## Changes
* Reintroduce a way to differentiate our preferences from Audacity's preferences to prevent confusion in our code between legacy versions of Audacity and modern versions of Saucedacity.

* More fixes and cleanups wherever possible (e.g., remove stop-gap solutions, namely `StackAllocator` which has a somewhat misleading name).

## What Could Make It
* Proper JACK support, per #63.

## Removals
None planned.