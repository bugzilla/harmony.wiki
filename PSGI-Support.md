Re-create the PSGI support that was added by LpSolit to the bugzilla master branch.

* Bugs
    * [Bug 1439266 - Add PSGI support to Harmony](https://bugzilla.mozilla.org/show_bug.cgi?id=1439266) 
* Pull Requests
    * [mozilla-bteam/bmo#401](https://github.com/mozilla-bteam/bmo/pull/401)

# Important changes

1. Provides an (so far undocumented) Bugzilla::Extension hook for adding to the plack builder env. This is used by the bzapi extension for instance.
2. init_page() is called within a CGI context.
3. CGI::Compile is loaded early to prevent spontaneous exits

# Outstanding Issues

1. This requires some change that possibly could impact BMO that need a BMO-er to review. Mostly about upgrading CGI.pm and changing some checks of `ENV{MOD_PERL}` to `BZ_PERSISTENT`
2. It is not clear if the app.psgi handles *all* static paths that apache would handle. Testing this is hard.

