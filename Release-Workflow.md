_Draft - ideas welcome_
# Howto release a new version
**Version number format: x.y.z (no v1.2.3!)**

## Prepare
* Close (+label) processed pull requests / issues
* Update milestones --> nothing open for the upcoming release
* [Actions](https://github.com/dev-sec/puppet-os-hardening/actions) must be "green" on latest build

## Release
1. Create new changelog
   - Create new branch `vx.y.z`
   - `metadata.json` update version number
   - Copy this file to `test/fixtures/`
   - Create changelog with `bundle exec rake changelog`
2. Create PR
   - `commit` message: "New release x.y.z" (signoff --> `-s`)
   - Tag commit with version number `x.y.z`
   - Push commit to upstream (also the new tag --> `--tags`)
   - Label PR with `no changelog`
3. Merge
4. Create release with changelog entries from `CHANGELOG.md` (mark headlines as H3 --> `###`)

## Deploy
* Adjust file permissions for Puppet Forge
  - Run `tools/fix_permissions`
  - _Hopefully this will be fixed in `pdk`?_
* Upload release to Puppet Forge
  - Create package with `pdk build`
  - Upload via website
  - _Should be automated with Travis CI in the future_
* On major releases:
  - Inform on Gitter
  - Write blog entry
