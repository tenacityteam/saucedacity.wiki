Saucedacity 1.2 is the latest development release of Saucedacity. It is planned to have the following features and changes:

1. Drop the 'IsSaucedacity' preference. This was...kind of useless anyways. [**Done**]
2. Add a new theme to Saucedacity. This is based on Audacity's default theme. (Audacity's theme will still be kept). [**In Progress**]
3. Add a Recording Options dialog Transport > Recording. [**Planned**]
4. Add a changelog to Saucedacity. This is taken from Audacity, although our implementation appears to be different from Audacity's. [**Done**].

# Release Info Table
| Name                  | Value                           |
|-----------------------|---------------------------------|
| Release Version       | 1.1                             |
| Release Date          | Unreleased                      |
| Audacity Version      | 3.0.4<sup>1</sup>               |
| Platform availability | Windows (x86, x64), Linux (x64) |

<sup>1</sup>It was planned to rebase off of Audacity 3.0.5, but this ultimately didn't happen.

# macOS Warning
This version of Saucedacity has a known issue that has already been fixed in Audacity 3.0.5 (our upstream counterpart) that could cause project corruption on macOS (see [this issue](https://github.com/audacity/audacity/issues/1571) for more info). This issue has unfortunately been given a lower priority since we lack the resources/manpower for macOS development.

It is planned to merge this fix into Saucedacity. Windows and Linux users are unaffected.