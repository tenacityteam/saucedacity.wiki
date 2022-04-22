Saucedacity 1.2 is the latest development release of Saucedacity. It will have the following features:

1. Drop the 'IsSaucedacity' preference. This was...kind of useless anyways. [**Done**]
2. Add a new theme to Saucedacity. This is based on Audacity's default theme. (Audacity's theme will still be kept). [**In Progress**]
  a. Maybe set the dark theme as the default theme?
3. Add a changelog to Saucedacity. This is taken from Audacity, although our implementation appears to be different from Audacity's. [**Done**].
4. Split looping from the play button, adding a dedicated loop button. [**In Progress**]
5. Bug fixes (namely #22) and removal of old obsolete code [**In Progress**]

# Release Info Table
| Name                  | Value                                          |
|-----------------------|------------------------------------------------|
| Release Version       | 1.2                                            |
| Release Date          | Unreleased                                     |
| Audacity Version      | 3.0.4<sup>1,2</sup>                            |
| Platform availability | Windows (x86, x64), macOS (Intel), Linux (x64) |

<sup>1</sup>It was planned to rebase off of Audacity 3.0.5, but this ultimately didn't happen.

<sup>2</sup>This includes a (cherry-picked) fix from Audacity 3.0.5, fixing an issue with possible data loss.

# macOS Warning
* ~~This version of Saucedacity has a known issue that has already been fixed in Audacity 3.0.5 (our upstream counterpart) that could cause project corruption on macOS (see [this issue](https://github.com/audacity/audacity/issues/1571) for more info). This issue has unfortunately been given a lower priority since we lack the resources/manpower for macOS development.~~

  ~~It is planned to merge this fix into Saucedacity. Windows and Linux users are unaffected.~~ **This issue had already been fix (or should be).**

* This will be the first release of Saucedacity that will be **guaranteed** to build on macOS thanks to a renewed interest in GitHub Actions. **It is not guaranteed that Saucedacity will run properly. This is a start in getting macOS support underway, although further progress on macOS will be halted by the continued fact that we lack access to any Mac hardware to test Saucedacity on.

  * Should you test Saucedacity on macOS, keep in mind that **OS X 10.9 to OS X 10.11 are not believed to be supported**. The minimum macOS SDK was raised to 10.12 due to the use of `uncaught_exceptions` in `lib-exceptions` (where OS X 10.9-10.11 lack a proper definition in their standard libraries).

# Build Changes
* Linux builds will now be provided as AppImages
* Windows installers will now be provided in addition to zip files
* macOS Intel binaries are available. In the future, we might test Apple Silicon builds.