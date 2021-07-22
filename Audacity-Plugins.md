Being an Audacity fork, Saucedacity will be able to support the same plugins Audacity does. However, ther

# Proposals

**Proposed by** `generic-pers0n`:

**Disable LADSPA Plugin support**. As LADSPA plugins for Audacity are either outdated, ancient, or unmaintained, I propose that we should go ahead and disable LADSPA Plugin support. **LV2 plugin support will be unaffected**. These types of plugins are essentially 'next-gen' LADSPA plugins and thus will not be disabled or removed anytime soon.

Furthermore, the option to enable LADSPA plugin support will be moved under the new proposed option `-Dsaucedacity_enable_legacy`. The option `-Daudacity_use_ladspa` will be removed.

*Have a proposal? Feel free to edit this page.*

# Issues
* Currently, in Saucedacity 1.0, no plugins show up under the 'Effects' and 'Generate' (along with similar) menus. This is regardless of platform as this has been reported on Windows **and** Linux (Pop!_OS 21.04). These plugins appear to be recognized, but they are not actually enabled. Not even plugins listed as 'Built-in' appears to be working.

* As Audacity plans to make its Windows build 64-bit, and while we already have a 64-bit Windows build, **32-bit plugins will not work in 64-bit builds** (at least on Windows). This is according to Audacity's release information for 3.0.3.