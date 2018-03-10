What can we do before the release of Bugzilla 6.0 in (August) 2018?

## [PSGI Support](https://bugzilla.mozilla.org/show_bug.cgi?id=1439266)

- [x] Re-create the PSGI support that was added by LpSolit to the bugzilla master branch.
- [x] Provides an (so far undocumented) Bugzilla::Extension hook for adding to the plack builder env. This is used by the bzapi extension for instance.
- [x] init_page() is called within a CGI context.
- [x] CGI::Compile is loaded early to prevent spontaneous exits
- [ ] explicitly prohibit running as a CGI
- [ ] Have Bugzilla::CGI actually be a Plack::Request object in disguise?
- [ ] Merge into BMO (ensure it does not cause regressions for mod_perl consumers)
- [ ] Verify (somehow) that all paths handled by apache are handled by PSGI

## Supporting UX
- [ ] Support Markdown comments (using CommonMark, or CommonMarkGFM (dylan's github flavored fork)
- [ ] New APIs -- possibly using Mojolicious makes this easier for UX work?

## Performance
- [x] Preload all templates into memory
- [x] (mod_perl only) don't stat .htaccess files
- [x] [Replace Bugzilla::Object `id()` and `name()` accessors with Class::XSAccessor](https://bugzilla.mozilla.org/show_bug.cgi?id=1273381)
- [ ] [Use HTML::Escape](https://github.com/mozilla-bteam/bmo/pull/322)
- [ ] [use Sereal for the database schema](https://github.com/mozilla-bteam/bmo/pull/321)

## Installation
- [ ] [It should be possible to install and update bugzilla without checksetup.pl](https://bugzilla.mozilla.org/show_bug.cgi?id=1442999)
- [ ] Easy to install for ubuntu, fedora, and archlinux users
- [ ] (**under consideration**) Fat-packable release artifact? w/o XS dependencies?

## Upgrading from previous versions should be tested
- [ ] [Upgrading from 4.2](https://bugzilla.mozilla.org/show_bug.cgi?id=1427884)
- [ ] Upgrading from 4.4
- [ ] Upgrading from 5.0
- [ ] Upgrading from 5.1
