**Warning: The information on this page might need verifying. Most information on this page is believed to be true, but it should be verified against Saucedacity's source code and other technical documentation. If anything there contradicts this page, please update this page accordingly.**

*- Added by generic-pers0n on 7/21/22*

---

**Starting in Saucedacity 1.2, we are aiming to target modern FFmpeg versions**. As a result, **we plan on dropping compatibility for FFmpeg 2.x, supporting only FFmpeg 4.x and 5**. This change is intended for all supported platforms, including Windows, macOS, and Linux (regardless of distro).

# Current Status on FFmpeg Support
As of Saucedacity 1.2 beta 1, FFmpeg support is completely broken. Exporting does not work at all (at least on Linux, tested on Pop!_OS).

It is believed that FFmpeg 2.x is supported in Saucedacity 1.2 beta 1, although the removal of some deprecated functions might have an impact.

# Plans for FFmpeg
For more information, see [PR#31](https://github.com/saucedacity/pull/31) for more information.
* Use Audacity's `lib-ffmpeg-support`. Currently under (see PR).
  * This looks to provide a better interface for FFmpeg support.
  * FFmpeg is finally working again. Yay!
* **Drop support for older versions of FFmpeg**. Planned.
  * FFmpeg 4.1 (and its libav equivalents) is going to be the planned minimum supported version of FFmpeg.
* **Drop the 'ffmpeg/' folder in `lib-src/`**.
  * Do we really need this anymore? This seems largely irrelevant considering our intention of targeting newer FFmpeg versions.

As always, if someone has an idea, please open an issue about it.