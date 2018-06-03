Welcome to the libPCA9685 wiki!

### RELEASE PROCESS

#### LOCAL
- Delete `develop` on local
- Clone `develop` onto local
- Update:
  - `develop` `CHANGELOG.md` release date, new unreleased version on local
  - `README.md` `TODOs` (if necessary)
- Push `develop` to `origin`

#### ORIGIN
- Squash and merge `develop` into `master` on `origin`
- Delete `develop` on `origin`

#### LOCAL
- Delete `develop` and `master` on local
- Clone `master` onto local
- Create new `develop` from `master`
- Update `CMakeLists.txt` to new unreleased version
- Push new `develop`

#### ORIGIN
- Create new `release` from `master` on `origin`

#### NETINST NOTE
- At least one `netinst.sh` script exists only on `develop`, so it's path is coded as on `develop` in `picontrol-netinst`.  When this script migrates to `master` the path should be updated to `master`.