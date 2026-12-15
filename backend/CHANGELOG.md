# Changelog

<!--
   You should *NOT* be adding new change log entries to this file.
   You should create a file in the news directory instead.
   For helpful instructions, please see:
   https://github.com/plone/plone.releaser/blob/master/ADD-A-NEWS-ITEM.rst
-->

<!-- towncrier release notes start -->

## 2.2.2 (2026-12-15)


### Bug fixes:

- Update to Plone 6.2.4. Includes security fixes. @davisagli 

## 2.2.1 (2026-11-24)


### Bug fixes:

- Use `document_view` as the default and only view of the Language Root Folder (LRF) content type, so Volto renders its blocks instead of a summary listing of its children. Existing multilingual sites are updated by an upgrade step. @sneridagh 

## 2.2.0 (2026-11-24)


### Internal:

- Updated pas.plugins.authomatic to 3.1.0. New sites get the `username_userid` user id factory instead of `uuid`; existing sites keep the factory they have configured. Existing sites are upgraded by the distribution upgrade step. @ericof 
- Updated pas.plugins.oidc to 2.1.0. The client secret is hidden in the OIDC control panel, and the userinfo endpoint method can be set there (new sites default to POST). Existing sites are upgraded by the distribution upgrade step. @ericof 
- Upgrade collective.person to 1.0.0b7. @iFlameing 

## 2.1.2 (2026-11-11)


### Bug fixes:

- Update to Plone 6.2.3. Fixes security vulnerabilities. @davisagli 

## 2.1.1 (2026-10-23)


### Bug fixes:

- Update to Plone 6.2.2.1. This includes security fixes for certifi, pip, plone.app.content,
  and Pillow. @davisagli 

## 2.1.0 (2026-09-18)


### New features:

- Changed the `blocks_config_mutator` write permission to the dedicated `kitconcept.can_edit_blocks_config` permission and granted it to `Manager` and `Site Administrator` via an upgrade step. @sneridagh 

## 2.0.0 (2026-09-17)

No significant changes.


## 2.0.0b8 (2026-09-17)


### Internal:

- Upgrade to Plone 6.2.2 @sneridagh 

## 2.0.0b7 (2026-07-28)


### Internal:

- Removed the dependency on `pkg_resources`, using `importlib.metadata` to report package versions instead, and consolidated the two `package_version` helpers into a single implementation. @ericof [#502](https://github.com/kitconcept/kitconcept-core/issues/502)
- Restricted the display layouts available on the Language Root Folder (LRF) content type to `summary_view`, removing the `full_view`, `tabular_view`, `album_view` and `folder_listing` layouts inherited from `plone.app.multilingual`, and set `summary_view` as its default view. Existing multilingual sites are updated by an upgrade step. @ericof [#503](https://github.com/kitconcept/kitconcept-core/issues/503)


### Tests

- Refactored the content type FTI behavior tests. @ericof 

## 2.0.0b6 (2026-07-24)

No significant changes.


## 2.0.0b5 (2026-07-24)


### Bug fixes:

- Use "clickable_profile_link' instead of 'disable_profile_link' @Tishasoumya-02 


### Tests

- Upgrade `pytest-plone` to version 1.1.0 and re-parent the acceptance remote-library bundle onto the kitconcept fixture, avoiding a duplicate Plone site under the new `keep_session` default. @ericof [#462](https://github.com/kitconcept/kitconcept-core/issues/462)

## 2.0.0b4 (2026-07-07)


### New features:

- Hid all add-ons managed by our package. @ericof 


### Bug fixes:

- Added missing upgrade step from 20260620001 to 20260701001 and added upgrade tests. @ericof 


### Internal:

- Bumped `plone.formblock` to `>=1.0.0a3`. @ericof [#452](https://github.com/kitconcept/kitconcept-core/issues/452)

## 2.0.0b3 (2026-07-06)


### New features:

- `create_site` now accepts a list of browser-layer interfaces and can install additional Generic Setup profiles during site creation. @ericof [#441](https://github.com/kitconcept/kitconcept-core/issues/441)


### Documentation:

- Rewrote the docstrings of the `utils.scripts` site-creation helpers in reStructuredText. @ericof [#441](https://github.com/kitconcept/kitconcept-core/issues/441)


### Tests

- Expanded test coverage for the site-creation script helpers, including an end-to-end `create_site` test. @ericof [#441](https://github.com/kitconcept/kitconcept-core/issues/441)

## 2.0.0b2 (2026-07-01)


### New features:

- Support Python 3.14. @ericof [#434](https://github.com/kitconcept/kitconcept-core/issues/434)
- Upgrade Products.CMFPlone to 6.2.1. @ericof [#435](https://github.com/kitconcept/kitconcept-core/issues/435)
- Add site-creation script helpers that read answers from environment variables, shared from the website and intranet distributions. @ericof [#436](https://github.com/kitconcept/kitconcept-core/issues/436)
- Upgrade collective.person to 1.0.0b6. @ericof 
- Upgrade kitconcept.voltolighttheme to 8.0.0a30. @ericof 
- Use `plone/server-builder:uv` base images and clean up the container skeleton. @ericof 


### Internal:

- Remove `.python-version` and update `.gitignore`. @ericof 

## 2.0.0b1 (2026-06-23)


### New features:

- Add plone.formblock dependency and uninstall collective.volto.formsupport. @ericof [#246](https://github.com/kitconcept/kitconcept-core/issues/246)
- Upgrade to Plone 6.2.0. @sneridagh [#387](https://github.com/kitconcept/kitconcept-core/issues/387)
- Added authentication support during site creation, with providers for Keycloak, OIDC, and Authomatic (GitHub and Google). @ericof [#414](https://github.com/kitconcept/kitconcept-core/issues/414)
- Added a `multilingual` Generic Setup profile and moved the LRF (Language Root Folder) type into it, so downstream projects no longer need to ship this configuration themselves. @ericof 
- Added reusable distribution `pre_handler`/`handler`/`post_handler` and site-creation utilities, removing the need for downstream projects to duplicate them. @ericof 


### Internal:

- Fixed a typo in the `move_rename_object` script docstring and refreshed the i18n locale files. @ericof 
- The package now uses native namespaces. @ericof 
- Update pytest-plone to version 1.0.0. @ericof 


### Tests

- Reworked the test fixtures to create the site through the distribution handlers (answers-driven), enabling multilingual content-type tests. @ericof 

## 2.0.0a20 (2026-06-15)

No significant changes.


## 2.0.0a19 (2026-05-15)

No significant changes.


## 2.0.0a18 (2026-05-06)

No significant changes.


## 2.0.0a17 (2026-05-06)


### Bug fixes:

- Update to plone.app.querystring 2.1.7 (includes fix for TypeError in event calendar
  block, and a fix for sort_on that was previously only in plone.app.querystring
  3.x). @davisagli 

## 2.0.0a16 (2026-05-06)


### Internal:

- Revert "Update to plone.app.querystring 2.1.6 @sneridagh [#120](https://github.com/kitconcept/kitconcept-core/issues/120)

## 2.0.0a15 (2026-05-06)


### Bug fixes:

- Update to plone.app.querystring 2.1.6 (fix for TypeError in event calendar block). @davisagli [#14](https://github.com/kitconcept/kitconcept-core/issues/14)
- Fix "Plone Site" objects not having `language` field by adding `plone.dublincore`. @jnptk 
- Upgrade to VLT 8a25.
  https://github.com/kitconcept/volto-light-theme/releases/tag/8.0.0a25 @sneridagh 

## 2.0.0a14 (2026-03-31)

No significant changes.


## 2.0.0a13 (2026-03-14)

No significant changes.


## 2.0.0a12 (2026-02-27)

No significant changes.


## 2.0.0a11 (2026-02-26)


### New features:

- Added pt_BR Translations. @humanaice [#105](https://github.com/kitconcept/kitconcept-core/issues/105)


### Internal:

- Add separate command for upgrading backend dependencies. @davisagli 
- Update translation. @iFlameing 

## 2.0.0a10 (2026-02-16)


### New features:

- Pinned plone.exportimport 2.0.0a2. It enables the RESTAPI services for export/import. @sneridagh 


### Bug fixes:

- Volto 19a25 VLT 8a16.
  See https://github.com/kitconcept/volto-light-theme/releases/tag/8.0.0a16 @sneridagh 

## 2.0.0a9 (2026-01-26)


### New features:

- Add script to move/rename content objects. @jnptk 
- Added a control panel setting for disabling the link for Person content types in teasers and listings. @iFlameing 


### Bug fixes:

- Update to plone.volto 5.2.4. Adds getRemoteUrl to default summary serialization. @jackahl @davisagli [#91](https://github.com/kitconcept/kitconcept-core/issues/91)


### Internal:

- Update to VLT 8a9: https://github.com/kitconcept/volto-light-theme/releases/tag/8.0.0a13 @sneridagh 
- Upgrade to Volto 6.1.4. @sneridagh 

## 2.0.0a8 (2026-01-15)


### New features:

- Add script for reindexing content. @jnptk 

## 2.0.0a7 (2026-01-14)


### Bug fixes:

- Fixed sticky menu cut off at the bottom on smaller screens @iRohitSingh
  Fixed double navigation in cards that contains inner links in its body. @sneridagh
  Fixed rearrangement of files in drag-and-drop of folderish content. @Tishasoumya-02 

## 2.0.0a6 (2025-12-11)


### Bug fixes:

- Rename Location criterion to Path. @davisagli [#222](https://github.com/kitconcept/kitconcept-core/issues/222)
- Update to collective.person 1.0.0b4 (fixes validation of username field). @davisagli 

## 2.0.0a5 (2025-12-08)


### New features:

- Update to VLT 8a9:
  https://github.com/kitconcept/volto-light-theme/releases/tag/8.0.0a9 @sneridagh 


### Bug fixes:

- Fixed backend deps due to typos in previous dist.plone.org incarnations. @sneridagh 

## 2.0.0a4 (2025-12-01)


### Internal:

- Several bugfixes. Update to VLT8a8. @sneridagh 

## 2.0.0a3 (2025-11-27)


### Internal:

- Update to VLT 8a7 (Razzle fork). @sneridagh 

## 2.0.0a2 (2025-11-13)


### Internal:

- Update to VLT8a6. @sneridagh 

## 2.0.0a1 (2025-11-11)


### Internal:

- Use native namespaces. @sneridagh [#vlt8a5](https://github.com/kitconcept/kitconcept-core/issues/vlt8a5)

## 2.0.0a0 (2025-11-04)


### Internal:

- Use Volto 19.0.0a3, vlt 8a3. @sneridagh 

## 1.0.0b7 (2025-11-04)


### Bug fixes:

- No significant changes. @sneridagh 

## 1.0.0b6 (2025-10-31)

No significant changes.


## 1.0.0b5 (2025-10-08)


### Bug fixes:

- Remove pinnings, update locks. @sneridagh 

## 1.0.0b4 (2025-10-07)


### New features:

- Misc fixes. Update Plone 6.1.3, Volto 18.28.0, VLT 7.3.0. @sneridagh [#64](https://github.com/kitconcept/kitconcept-core/issues/64)

## 1.0.0b3 (2025-10-01)


### Bug fixes:

- Added smartTextRenderer, fix icons in calendar, fix low res images in cards, fix regression in teasers in edit mode. @sneridagh 

## 1.0.0b2 (2025-09-29)


### Bug fixes:

- Fixed CSS issue with top blocks. Upgrade to Volto 18.27.2 and VLT 7.1.0 @sneridagh 

## 1.0.0b1 (2025-09-26)

No significant changes.


## 1.0.0b0 (2025-09-25)


### Internal:

- Use VLT 7.0.0 final. @sneridagh 

## 1.0.0a31 (2025-09-24)


### Bug fixes:

- Update to kitconcept.voltolighttheme 7.0.0b7. @davisagli 

## 1.0.0a30 (2025-09-18)


### New features:

- Transfer core features from intranet distribution to here: TTWCustomCSS and TTWBlocksConfig. @sneridagh [#53](https://github.com/kitconcept/kitconcept-core/issues/53)


### Bug fixes:

- Builder image: Always compile .mo files, even if they are already present. @ericof 


### Internal:

- Update to VLT 7b5. @sneridagh 

## 1.0.0a29 (2025-09-17)


### Internal:

- Move the office_phone and fax to collective.contact_behaviours. @iFlameing 

## 1.0.0a28 (2025-09-16)


### New features:

- Add behavior `kitconcept.core.additional_contact_info` with fields address, office_phone and fax field. @iFlameing 
- Person: Add behavior `kitconcept.core.biography` with field `biography`. @ericof 


### Bug fixes:

- Use VLT 7b4 and plonegovbr/social-media 2.0.0a8. @sneridagh 

## 1.0.0a27 (2025-09-15)


### Internal:

- Added missing upgrade step in previous version (1.0.0a26). @sneridagh 

## 1.0.0a26 (2025-09-15)


### Bug fixes:

- Fixed blocks behavior removal by getting rid of `model_schema` from c.person. @sneridagh 

## 1.0.0a25 (2025-09-12)


### Bug fixes:

- Update to kitconcept.voltolighttheme 7.0.0b2. @davisagli 

## 1.0.0a24 (2025-09-12)


### Bug fixes:

- Fix translations of Person behaviors. @davisagli 
- Upgrade to collective.person 1.0.0b2 to improve the Person schema. @davisagli 

## 1.0.0a23 (2025-09-08)


### Bug fixes:

- Fixed slider flag position button in simple variant. Changed svg events calendar variant. Update VLT 7a28. @sneridagh 

## 1.0.0a22 (2025-09-04)


### Bug fixes:

- Fix person grid teasers in edit mode. Update VLT 7a27. @sneridagh 

## 1.0.0a21 (2025-09-03)


### Bug fixes:

- Fix image widget and new slider variant. Update to VLT 7a26. @sneridagh 

## 1.0.0a20 (2025-09-03)


### New features:

- Update core to Plone 6.1.2 @sneridagh [#39](https://github.com/kitconcept/kitconcept-core/issues/39)
- Move from `preview_image_link` to `kitconcept.core.person_image` attribute-based field. @sneridagh [#40](https://github.com/kitconcept/kitconcept-core/issues/40)


### Internal:

- Due to a problem with the last release, re-releasing. @sneridagh 

## 1.0.0a19 (2025-09-03)


### New features:

- Update core to Plone 6.1.2 @sneridagh [#39](https://github.com/kitconcept/kitconcept-core/issues/39)
- Move from `preview_image_link` to `kitconcept.core.person_image` attribute-based field. @sneridagh [#40](https://github.com/kitconcept/kitconcept-core/issues/40)

## 1.0.0a18 (2025-09-01)


### Bug fixes:

- Several VLT bugfixes. Update to VLT 7a25. @sneridagh 

## 1.0.0a17 (2025-08-26)


### Bug fixes:

- Fixed person images for search block. Update to VLT 7a24. @sneridagh 

## 1.0.0a16 (2025-08-25)


### New features:

- Update to Volto 18.24.0 and VLT 7a23. @sneridagh [#36](https://github.com/kitconcept/kitconcept-core/issues/36)

## 1.0.0a15 (2025-07-25)


### Internal:

- Update to VLT 7a19 @sneridagh 

## 1.0.0a14 (2025-07-23)

No significant changes.


## 1.0.0a13 (2025-07-17)


### Internal:

- Update VLT 7a15. @sneridagh 

## 1.0.0a12 (2025-07-10)


### Internal:

- Added new event calendar block.
  Added `footer_main_logo_inversed` image field to kitconcept.footer behavior, and related frontend code.
  Several fixes.
  Update to VLT 7a14. @sneridagh 

## 1.0.0a11 (2025-06-18)


### Bug fixes:

- Update to use VLT 7a13. @sneridagh 

## 1.0.0a10 (2025-06-18)


### Internal:

- Update to VLT 7a12. @sneridagh 

## 1.0.0a9 (2025-06-13)


### Bug fixes:

- Bring back Barceloneta Theme to ClassicUI. @sneridagh 


### Internal:

- Update Volto 18.23.0 and VLT 7a11. @sneridagh 

## 1.0.0a8 (2025-06-10)


### Internal:

- Update to VLT 7a10. Fixes CSS styling Person Teaser top. @sneridagh 

## 1.0.0a7 (2025-06-09)


### Internal:

- Update to VLT 7a9. @sneridagh 

## 1.0.0a6 (2025-06-06)


### Breaking changes:

- Use VLT 7a6. @sneridagh 


### Internal:

- Improved tests checking the position of the behavior. @sneridagh 
- Use VLT 7a8. @sneridagh 

## 1.0.0a5 (2025-05-23)


### New features:

- Added c.person as dependency, move person related things from k.intranet. @sneridagh [#13](https://github.com/kitconcept/kitconcept-core/issues/13)


### Internal:

- Update to VLT 6.1.0. @sneridagh 

## 1.0.0a4 (2025-05-16)


### Bug fixes:

- Fix migration tool exception access without a site hook being set. @ericof [#11](https://github.com/kitconcept/kitconcept-core/issues/11)

## 1.0.0a3 (2025-05-15)


### Internal:

- Explicitly add all content types to our generic setup profile. @sneridagh 
- Refactor site creation function to use three distinct profiles: base, cmfdependencies and dependencies. The later one is responsible for installing, on first run, the add-on dependencies for kitconcept.core. @ericof 
- Upgrade kitconcept.voltolighttheme to version 6.0.1 @sneridagh 
- Upgrade plone.volto to version 5.1.0 @ericof 


### Tests

- Add FTI tests for all content types. @ericof 
- Create a testing distribution to be used in internal tests. @ericof 

## 1.0.0a2 (2025-05-13)


### New features:

- Upgrade plone.restapi to version 9.14.0 @ericof [#6](https://github.com/kitconcept/kitconcept-core/issues/6)


### Internal:

- Remove old portlets registration -- but keep portlet managers (as they are required by other packages). @ericof [#3](https://github.com/kitconcept/kitconcept-core/issues/3)
- Pin Python to version 3.12 in pyproject.toml. @ericof [#4](https://github.com/kitconcept/kitconcept-core/issues/4)

## 1.0.0a1 (2025-05-09)


### New features:

- Add collective.volto.formsupport / collective.honeypot as dependencies. @ericof 
- Add kitconcept.voltolighttheme as dependency. @ericof 
- Add plonegovbr.socialmedia as dependency. @ericof
