What can we do before the release of Bugzilla 6.0 in (August) 2018?

## PSGI Support

- [x] Re-create the PSGI support that was added by LpSolit to the bugzilla master branch.
- [x] Provides an (so far undocumented) Bugzilla::Extension hook for adding to the plack builder env. This is used by the bzapi extension for instance.
- [x] init_page() is called within a CGI context.
- [x] CGI::Compile is loaded early to prevent spontaneous exits
- [_] Merge into BMO (ensure it does not cause regressions for mod_perl consumers)
- [_] Verify (somehow) that all paths handled by apache are handled by PSGI

## Performance Improvements over the last Bugzilla Release
- [x] Preload all templates into memory
- [x] (mod_perl only) don't stat .htaccess files
- [x] Replace Bugzilla::Object `id()` and `name()` accessors with Class::XSAccessor [Bug 1273381](https://bugzilla.mozilla.org/show_bug.cgi?id=1273381)
- [_] Use HTML::Escape [#322](https://github.com/mozilla-bteam/bmo/pull/322)
- [_] use Sereal for the database schema

## Installation Improvements
- [_] Checksetup is replaced with separate database migration scripts, etc
