What can we do before the release of Bugzilla 6.0 in (August) 2018?

## Global navigation

- [x] [UX analysis](https://kyoshino.github.io/bugzilla-ux/global-navigation-analysis/)
- [x] [Implement compact, fixed header](https://bugzilla.mozilla.org/show_bug.cgi?id=1376826)
- [x] [Remove footer](https://bugzilla.mozilla.org/show_bug.cgi?id=1420771)
- [x] [Implement Requests quick look dropdown](https://bugzilla.mozilla.org/show_bug.cgi?id=1428641)
- [ ] [Improve sign-in experience](https://bugzilla.mozilla.org/show_bug.cgi?id=1420769)
- [ ] [Enhance search bar](https://bugzilla.mozilla.org/show_bug.cgi?id=1376836)

## Site-wide redesign

- [ ] [Create & implement new style guide](https://bugzilla.mozilla.org/show_bug.cgi?id=1377977)
- [ ] Implement responsive design (basic mobile support; more optimizations to follow)
- [ ] Add dark theme

## Bug detail page

- [ ] UX analysis
- [ ] Implement 2-column layout
- [ ] [Enable emoji support](https://bugzilla.mozilla.org/show_bug.cgi?id=1253535)
    - [ ] [Implement comment reactions with emoji](https://bugzilla.mozilla.org/show_bug.cgi?id=1421401)
- [ ] [Enable Markdown support](https://bugzilla.mozilla.org/show_bug.cgi?id=1333594)
    - [ ] Implement Markdown editor (format toolbar) as seen in [BzDeck](https://twitter.com/BzDeck/status/728299177986408448)
- [ ] Implement attachment overlay (drag & drop, multiple file support)
- [ ] Show images inline
- [ ] Use syntax highlighting for patches
- [ ] Implement "unread comments below" separator and auto-scroll using the [`bug_user_last_visit`](https://bmo.readthedocs.io/en/latest/api/core/v1/bug-user-last-visit.html) API method
- [ ] Implement handy tagging tool (that replaces keywords)

## Search results page

- [ ] UX analysis
- [ ] Ajaxify results loader
- [ ] Ajaxify column customizability (use [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API) instead of cookies)
- [ ] Make table header fixed
- [ ] Implement filter (at least Status)
- [ ] Implement simple list for mobile as well as Detail View that can be switched from the traditional tabular List View (as seen in [BzDeck](https://github.com/bzdeck/bzdeck/wiki), [Buggy](https://www.peterbe.com/plog/buggy) and JIRA)
- [ ] Reorganize alternate formats, saved search, etc. as a toolbar

## Home page

- [ ] Experiment personalized inbox as seen in BzDeck (maybe using an old school `<iframe>` for the first round; more work in Bugzilla 7)

## Misc.

- [x] [Reimplement Google Analytics on bugzilla.mozilla.org](https://bugzilla.mozilla.org/show_bug.cgi?id=1379607)
- [ ] [Modify product selector layout on Browse and Enter Bug pages](https://bugzilla.mozilla.org/show_bug.cgi?id=1419973)
- [ ] Implement password generator or requirements checker
- [ ] Organize scattered documents/help on Wiki, Read the Docs, in-product pages
- [ ] [Provide new favicon](https://bugzilla.mozilla.org/show_bug.cgi?id=1241904)

## Non-product stuff

- [ ] Develop UX brief, high-level plan
- [ ] Create blog
- [ ] Triage UI bugs on Bugzilla
- [ ] Design Bugzilla API v2