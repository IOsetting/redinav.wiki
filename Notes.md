# Notes

## Submodules
There are totally 7 submodules, each contains additional submodules, part of these are required in compilation.
```bash
asyncfuture/     # no submodules
easyloggingpp/   # no submodules
libssh2/         # no submodules
openssl/         # 3 submodules: boringssl, krb5, pyca-cryptography, init:no
qredisclient/    # 1 submodule: hiredis, init:yes
qsshclient/      # 1 submodule: libssh2, init:no
qt-unix-signals/ # no submodules
```
## Init submodules
Don't init the submodules with `--recursive` option, init them separately
```shell
cd $REDINAV_DIR
git submodule update --init 3rdparty/asyncfuture
git submodule update --init 3rdparty/easyloggingpp
git submodule update --init 3rdparty/qt-unix-signals
git submodule update --init 3rdparty/qsshclient
git submodule update --init 3rdparty/qredisclient
cd 3rdparty/qredisclient
git submodule update --init 3rdparty/hiredis
```
## Review the commit ID of each submodule
```shell
$ git submodule status 
 dc9dda52360737c2226195ecf051f6e57f3d7a0c 3rdparty/asyncfuture (qpm/0.4.1)
 a5317986d74b6dd3956021cb7fbb0669cce398b2 3rdparty/easyloggingpp (v9.80-431-ga531798)
 42d37aa63129a1b2644bf6495198923534322d64 3rdparty/libssh2 (libssh2-1.9.0)
 8e813c085ac43ca6a58a20f7982b26ed31dc326a 3rdparty/openssl (OpenSSL_1_1_1h-21-g8e813c085a)
 a3b064cb59950542fbeaeef1a9955f102f610870 3rdparty/qredisclient (heads/pos)
 6fa7fb7993303c3694bb4b63ec4107697fa6ccfc 3rdparty/qsshclient (heads/master)
 d6a1d12053c4176d1f693fa083752004c3023bce 3rdparty/qt-unix-signals (heads/master)
$ cd 3rdparty/qredisclient/
$ git submodule status 
 685030652cd98c5414ce554ff5b356dfe8437870 3rdparty/hiredis (v0.14.0)
```
## Restore the workspace
In case you made any changes to the project folder, you can use following commands to revert it back to its original stat
```shell
# Remove all files from staged list
git restore --staged <file_path>
# Restore all files to the last commit
git checkout -- .
# Reset the tracked files
git reset --hard
# Remove all untracked files
git clean -xfdf
```
If you have initialized some submodules and want to restore it back to empty stat, use the following commands
```shell
#1 Remove the submodule entry from .git/config:
git submodule deinit -f path/to/submodule
#2 Remove the submodule repository from the superproject's .git/modules directory:
rm -rf .git/modules/path/to/submodule
#3 Remove the submodule directory located at path/to/submodule:
git rm -f path/to/submodule
# Unstage the changes
git restore --staged .gitmodules
git restore --staged path/to/submodule
# Restore to last commit
git checkout -- .
```