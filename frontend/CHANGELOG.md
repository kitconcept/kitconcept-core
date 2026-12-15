# Changelog

<!-- You should *NOT* be adding new change log entries to this file.
     You should create a file in the news directory instead.
     For helpful instructions, please see:
     https://6.docs.plone.org/contributing/index.html#contributing-change-log-label
-->

<!-- towncrier release notes start -->

## 2.2.2 (2026-12-15)

## 2.2.1 (2026-11-24)

## 2.2.0 (2026-11-24)

### Feature

- Add the reserved `"*"` key to the blocks configuration DSL to set the themes of all blocks at once. A block's own `themes` entry still takes precedence. @sneridagh 
- Let blocks list more keys of their config that the blocks configuration DSL may replace, in `ttwConfigurable`, with the type their value must have. The Highlight and Slider blocks use it for `descriptionColors` and `flagColors`. All theme lists and allowed values are checked before they are applied. @sneridagh 

### Bugfix

- Fix the blocks configuration of a site or subsite staying active after navigating away from it: the configuration is now always merged onto the settings from code, and they are restored when the content has no blocks configuration. @sneridagh 

### Internal

- Update to volto 19.8.1 @iFlameing 

## 2.1.2 (2026-11-11)

### Internal

- Update to volto 19.7.0 for development. @davisagli 

## 2.1.1 (2026-10-23)

### Internal

- Update to volto 19.5.1 for development. @davisagli 

## 2.1.0 (2026-09-18)

## 2.0.0 (2026-09-17)

## 2.0.0-beta.8 (2026-09-17)

### Internal

- Update Volto and VLT. @sneridagh 

## 2.0.0-beta.7 (2026-07-28)

## 2.0.0-beta.6 (2026-07-24)

## 2.0.0-beta.5 (2026-07-24)

### Bugfix

- Fix the size of i icon in toast @Tishasoumya-02 

## 2.0.0-beta.4 (2026-07-07)

## 2.0.0-beta.3 (2026-07-06)

## 2.0.0-beta.2 (2026-07-01)

## 2.0.0-beta.1 (2026-06-23)

### Internal

- Upgrade to Volto 19.1.0. @sneridagh 

## 2.0.0-alpha.20 (2026-06-15)

### Internal

- Move ReturnToOriginalToast from k.intra to k.core @Tishasoumya-02 

## 2.0.0-alpha.19 (2026-05-15)

### Feature

- Add "Customized Select" facet for search and event calendar blocks. @davisagli 

## 2.0.0-alpha.18 (2026-05-06)

## 2.0.0-alpha.17 (2026-05-06)

## 2.0.0-alpha.16 (2026-05-06)

## 2.0.0-alpha.15 (2026-05-06)

### Bugfix

- Upgrade to VLT 8a25.
  https://github.com/kitconcept/volto-light-theme/releases/tag/8.0.0a25 @sneridagh 

### Internal

- Improved and fixed script for upgrading project based dists. @sneridagh [#115](https://github.com/kitconcept/kitconcept-core/issue/115)

## 2.0.0-alpha.14 (2026-03-31)

### Feature

- Moved the `kitconcept.blocks.config` inherit expander in here from the intranet distribution. @sneridagh 
- Use timestamp and site title to name export file. @danalvrz 

## 2.0.0-alpha.13 (2026-03-14)

### Breaking

- Removed add-ons from frontend, moved to the distributions. @sneridagh 
- Replaced support of `@mbarde/volto-image-crop-widget` with `@plone-collective/volto-image-editor`. @sneridagh 

### Feature

- Improve UX on Export Import control panel and add missing German translations. @danalvrz 

### Internal

- Use Volto 19a27.
  See https://github.com/plone/volto/releases/tag/19.0.0-alpha.27 @sneridagh 

## 2.0.0-alpha.12 (2026-02-27)

### Bugfix

- Fix content export. @davisagli 

## 2.0.0-alpha.11 (2026-02-26)

### Feature

- Include `scripts` folder with the files needed to setup a project based on a distribution. @sneridagh [#101](https://github.com/kitconcept/kitconcept-core/issue/101)
- Add controlpanel to export and import content. @iFlameing 

### Internal

- Added pt_BR Translations. @humanaice [#105](https://github.com/kitconcept/kitconcept-core/issue/105)
- Remove VLT as a direct dependency of `@kitconcept/core`.
  The specific version should be managed in a distribution instead.
  This avoids the need to release `@kitconcept/core` just to include a new release of VLT.
  @davisagli 

## 2.0.0-alpha.10 (2026-02-16)

### Bugfix

- Volto 19a25 VLT 8a16.
  See https://github.com/kitconcept/volto-light-theme/releases/tag/8.0.0a16 @sneridagh 

## 2.0.0-alpha.9 (2026-01-26)

### Internal

- Update to VLT 8a9: https://github.com/kitconcept/volto-light-theme/releases/tag/8.0.0a13 @sneridagh 

## 2.0.0-alpha.8 (2026-01-15)

### Internal

- Remove `Contents` customization for the D&D files, since it's core now. @sneridagh 

## 2.0.0-alpha.7 (2026-01-14)

### Bugfix

- Fixed sticky menu cut off at the bottom on smaller screens @iRohitSingh
  Fixed double navigation in cards that contains inner links in its body. @sneridagh
  Fixed rearrangement of files in drag-and-drop of folderish content. @Tishasoumya-02 

## 2.0.0-alpha.6 (2025-12-11)

## 2.0.0-alpha.5 (2025-12-08)

### Feature

- Add feature of drag and drop files in folder contents @Tishasoumya-02 
- Update to VLT 8a9:
  https://github.com/kitconcept/volto-light-theme/releases/tag/8.0.0a9 @sneridagh 

## 2.0.0-alpha.4 (2025-12-01)

### Internal

- Several bugfixes. Update to VLT8a8. @sneridagh 

## 2.0.0-alpha.3 (2025-11-27)

### Internal

- Update to VLT 8a7 (Razzle fork). @sneridagh 

## 2.0.0-alpha.2 (2025-11-13)

### Internal

- Update to VLT8a6. @sneridagh 
- Update to Volto 19a13. @sneridagh 

## 2.0.0-alpha.1 (2025-11-11)

### Feature

- New styleDefinitions registry powered. Improved ColorSwatch component. @sneridagh [#vlt8a5](https://github.com/kitconcept/kitconcept-core/issue/vlt8a5)

### Bugfix

- Fixed intranet header. Fixed sticky menu. @sneridagh [#vlt8a5](https://github.com/kitconcept/kitconcept-core/issue/vlt8a5)

## 2.0.0-alpha.0 (2025-11-04)

### Internal

- Use Volto 19.0.0a3, vlt 8a3. @sneridagh 

## 1.0.0-beta.7 (2025-11-04)

### Bugfix

- Several bugfixes. @sneridagh 

## 1.0.0-beta.6 (2025-10-31)

### Internal

- Several fixes - Update Volto to 18.29.0.
  Several fixes including File in listings missing pipe - Update to VLT 7.5.1 @sneridagh 

## 1.0.0-beta.5 (2025-10-08)

### Bugfix

- Update to Volto 18.28.1. @sneridagh 

## 1.0.0-beta.4 (2025-10-07)

### Feature

- Misc fixes. Update Plone 6.1.3, Volto 18.28.0, VLT 7.3.0. @sneridagh [#64](https://github.com/kitconcept/kitconcept-core/issue/64)

## 1.0.0-beta.3 (2025-10-01)

### Bugfix

- Added smartTextRenderer, fix icons in calendar, fix low res images in cards, fix regression in teasers in edit mode. @sneridagh 

## 1.0.0-beta.2 (2025-09-29)

### Bugfix

- Fixed CSS issue with top blocks. Upgrade to Volto 18.27.2 and VLT 7.1.0 @sneridagh 

## 1.0.0-beta.1 (2025-09-26)

### Bugfix

- Update volto-authomatic to 3.0.0-alpha.6. @iFlameing 

## 1.0.0-beta.0 (2025-09-25)

### Internal

- Use VLT 7.0.0 final. @sneridagh 

## 1.0.0-alpha.31 (2025-09-24)

### Bugfix

- Update to @kitconcept/volto-light-theme 7.0.0-beta.7. @davisagli 

## 1.0.0-alpha.30 (2025-09-18)

### Feature

- Transfer core features from intranet distribution to here: TTWCustomCSS and TTWBlocksConfig. @sneridagh [#53](https://github.com/kitconcept/kitconcept-core/issue/53)

### Bugfix

- Better buttons in slider add item. Refresh content button in slider. @sneridagh 

## 1.0.0-alpha.29 (2025-09-17)

## 1.0.0-alpha.28 (2025-09-16)

### Bugfix

- Fixed theme CSS properties injection in add/edit view. Several CSS fixes. Use VLT 7b4 and plonegovbr/social-media 2.0.0a8. @sneridagh 

## 1.0.0-alpha.27 (2025-09-15)

## 1.0.0-alpha.26 (2025-09-15)

## 1.0.0-alpha.25 (2025-09-12)

### Bugfix

- Update to @kitconcept/volto-light-theme 7.0.0-beta.2. @davisagli 
- Update to Volto 18.26.0. @davisagli 

## 1.0.0-alpha.24 (2025-09-12)

## 1.0.0-alpha.23 (2025-09-08)

### Bugfix

- Fixed slider flag position button in simple variant. Changed svg events calendar variant. Update VLT 7a28. @sneridagh 

## 1.0.0-alpha.22 (2025-09-04)

### Bugfix

- Fix person grid teasers in edit mode. Update VLT 7a27. @sneridagh 

## 1.0.0-alpha.21 (2025-09-03)

### Bugfix

- Fix image widget and new slider variant. Update to VLT 7a26. @sneridagh 

## 1.0.0-alpha.20 (2025-09-03)

### Internal

- Due to a problem with the last release, re-releasing. @sneridagh 

## 1.0.0-alpha.19 (2025-09-03)

### Feature

- Update to Volto 18.25.0 @sneridagh 

## 1.0.0-alpha.18 (2025-09-01)

### Bugfix

- Several VLT bugfixes. Update to VLT 7a25. @sneridagh 

## 1.0.0-alpha.17 (2025-08-26)

### Bugfix

- Fixed person images for search block. Update to VLT 7a24. @sneridagh 

## 1.0.0-alpha.16 (2025-08-25)

### Feature

- Update to Volto 18.24.0 and VLT 7a23. @sneridagh [#36](https://github.com/kitconcept/kitconcept-core/issue/36)

## 1.0.0-alpha.15 (2025-07-25)

### Internal

- Update to VLT 7a19 @sneridagh 

## 1.0.0-alpha.14 (2025-07-23)

### Internal

- Revert #31 @sneridagh [#32](https://github.com/kitconcept/kitconcept-core/issue/32)
- Update to VLT 7a18. @sneridagh 

## 1.0.0-alpha.13 (2025-07-17)

### Internal

- Update VLT 7a15. @sneridagh 

## 1.0.0-alpha.12 (2025-07-10)

### Internal

- Added new event calendar block.
  Added `footer_main_logo_inversed` image field to kitconcept.footer behavior, and related frontend code.
  Several fixes.
  Update to VLT 7a14. @sneridagh 

## 1.0.0-alpha.11 (2025-06-18)

### Bugfix

- Fixed default `selectedItemAttrs` for Teaser to include Person specific attributes. @sneridagh
  Update to use VLT 7a13. 

## 1.0.0-alpha.10 (2025-06-18)

### Feature

- Add `volto-carousel-block` and `volto-logos-block` as addons. @jnptk 

### Internal

- Update to VLT 7a12. Fixes several CSS issues with persons variants. @sneridagh 

## 1.0.0-alpha.9 (2025-06-13)

### Internal

- Update Volto 18.23.0 and VLT 7a11. @sneridagh 

## 1.0.0-alpha.8 (2025-06-10)

### Internal

- Update to VLT 7a10. Fixes CSS styling Person Teaser top. @sneridagh 

## 1.0.0-alpha.7 (2025-06-09)

### Internal

- Update to VLT 7a9 - Fixed Person Teaser CSS.  @sneridagh 

## 1.0.0-alpha.6 (2025-06-06)

### Breaking

- Use VLT 7a6. @sneridagh 

### Internal

- Update volto-authomatic 3.0.0-alpha.3. Fixed CSS in login form. @sneridagh 
- Use VLT 7a8. @sneridagh 

## 1.0.0-alpha.5 (2025-05-23)

### Feature

- Customize UpgradeControlPanel to use our VersionOverview component. @ericof 

### Bugfix

- Fixed the color in links in slate block in edit mode. @sneridagh 

## 1.0.0-alpha.4 (2025-05-16)

## 1.0.0-alpha.3 (2025-05-15)

### Feature

- Update @kitconcept/volto-light-theme to version 6.0.1 @sneridagh 

### Bugfix

- Set `config.settings.supportedLanguages` to 'en' and 'de'. @sneridagh 

### Internal

- Set `filterBlobs` to true in mrs.developer.json. @sneridagh 

## 1.0.0-alpha.2 (2025-05-13)

### Feature

- Upgrade @plone/volto to version 18.20.0. @ericof 

### Internal

- Rename packages/core to packages/kitconcept-core to avoid confusion with Volto core checkout. @ericof [#5](https://github.com/kitconcept/kitconcept-core/issue/5)

## 1.0.0-alpha.1 (2025-05-09)

### Feature

- Add @kitconcept/volto-light-theme as dependency. @ericof 
- Add @plonegovbr/socialmedia as dependency. @ericof 
- Add volto-form-block as dependency. @ericof 
- Use @plone/volto version 18.19.0 @ericof
