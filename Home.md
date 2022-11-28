# rsync-with-ssh-agent

Sync files by rsync with SSH key, agent and passphrase

## Synopsis

```yaml
- uses: mschmitt/rsync-with-ssh-agent@v2
  with:
      SSH_KEY: ${{ secrets.SSH_KEY }}
      SSH_PASSPHRASE: ${{ secrets.SSH_PASSPHRASE }}
      SSH_USER: ${{ secrets.SSH_USER }}
      SSH_HOST: ${{ secrets.SSH_HOST }}
      SSH_PORT: ${{ secrets.SSH_PORT }}
      RSYNC_LOCAL_PATH: .
      RSYNC_REMOTE_PATH: .
      RSYNC_OPTIONS: '--include .htaccess --exclude ".*" --recursive --delete-excluded --verbose --dry-run'
```

## Description

An rsync uploader that is believed to offer a reasonable amount of security, due to its support for an SSH passphrase.

Together with [restricted rsync](https://download.samba.org/pub/rsync/rrsync.1) on the receving end (`rrsync`, see _Application Note_ below), it should be able to securely handle most upload scenarios.

## Inputs

* Mandatory
    * `SSH_HOST`
    * `SSH_USER`
    * `SSH_KEY`
    * `SSH_PASSPHRASE`
* Optional
    * `SSH_PORT` (default: 22)
    * `RSYNC_LOCAL_PATH` (default: .)
    * `RSYNC_REMOTE_PATH` (default: .)
    * `RSYNC_OPTIONS` (default: empty)

## Notes

### Rsync options and parameters
* **v2** of the action **has dropped ALL** previously implied `rsync` options. Please construct them according to the `rsync` [manual page](https://download.samba.org/pub/rsync/rsync.1) and the provided examples.
* `RSYNC_LOCAL_PATH` ending in a slash transfers the directory contents, no slash transfers the directory itself. (See `man rsync`: [_USAGE_](https://download.samba.org/pub/rsync/rsync.1#USAGE))
* Spaces in `RSYNC_REMOTE_PATH` *must* be backslash-escaped. Better avoid them altogether. (See `man rsync`: [_ADVANCED_USAGE_](https://download.samba.org/pub/rsync/rsync.1#ADVANCED_USAGE))

### Authentication

* SSH with password instead of key is not supported and never will be.
* Untested with empty passphrase.

### Remote deletion

* The option `--delete-excluded`  (implying `--delete`) has been dropped from the `rsync` options in **v2** of the action, along with all other previously implied options.
* In order to avoid data loss on the receiving end, the usual precautions apply:
  * **Test remote deletion** by also adding `--dry-run --verbose` in `RSYNC_OPTIONS` and observe its behaviour from the job's output.
  * **Carefully check job output for unwanted _delete_ output** before setting `RSYNC_OPTIONS` without the `--dry-run` option.
  * **Risk of catastrophic data loss** is greatly reduced if used with `rrsync` on the receiving end (see _Application note_ below).

### Compatibility

* Should be sufficiently cross-platform due to removal of `bash` specific features.
* May require additional installation of `ssh` and `rsync` in the environment. This is *not* required on Gitlab's _Ubuntu_ runners.

### Privacy

It's totally acceptable to store `SSH_HOST`, `SSH_USER`, `SSH_PORT` and `RSYNC_REMOTE_PATH` as secrets to obfuscate the upload destination on public repositories.

## Application note

The author uses per-repository SSH keys and configures the receiving _rsync_ in _~/.ssh/authorized_keys_ as follows:

```
restrict,command="rrsync /foo/deploy" ssh-ed25519 AAAAC3...
```

`rrsync` (_restricted rsync_) is part of the `rsync` package.

## Examples

Destructive examples will always use the `--dry-run ` option, which will need to be removed after testing.

### Include/exclude order

Includes go before excludes. Include _.htaccess_, but exclude all other dotfiles and -dirs:

`RSYNC_OPTIONS: '--include .htaccess --exclude ".*"'`

### Remote delete, including excluded files

Use `--delete-excluded` instead of `--delete`:

`RSYNC_OPTIONS: '--include .htaccess --exclude ".*" --recursive --delete-excluded --verbose --dry-run'`

### Remote delete, but don't delete .well-known

Exclude the remote directory that is supposed to not be deleted, and make sure to use the standalone `--delete` option:

`RSYNC_OPTIONS: '--recursive --exclude .well-known --delete --verbose --dry-run'`

## See it in use

* https://github.com/mschmitt/littlelink/tree/persona/informal/.github/workflows
* https://github.com/mschmitt/rsync-with-ssh-agent/blob/main/.github/workflows
* https://github.com/mschmitt/c3esperanto-retejo/blob/main/.github/workflows
* https://github.com/mschmitt/littlelink/tree/persona/informal/.github/workflows

## License

```
MIT License

Copyright (c) 2022 Martin Schmitt

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
