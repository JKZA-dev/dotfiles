# Bootstrap

`run-ansible.sh` is interactive and needs a TTY; over SSH use `ssh -t`. It aborts immediately without one.

Run it as your normal user, never with `sudo`: as root `$HOME` is `/root`, so it would clone and configure `/root/dotfiles` instead of yours. The script refuses to run as root and calls `sudo` itself where needed.

On Fedora it warns up front when `authselect` has `with-fingerprint` enabled. sudo then asks for a fingerprint before the password, which Ansible's become does not recognise, so the first `become` task fails with "Timed out waiting for become success or become password prompt". Disable it for the run with `sudo authselect disable-feature with-fingerprint` and re-enable it afterwards with `enable-feature`.

## Order
1. Questions: mode, gaming and KDE profile (desktop), SSH key, Git remote.
2. Prerequisites: `dnf install git git-lfs ansible` on Fedora. On macOS, Homebrew if missing, then `brew install git git-lfs ansible`.
3. Repo: clone with `--recurse-submodules`, or `pull --ff-only` and `submodule update --init`.
4. `ansible-galaxy collection install`, then `ansible-playbook setup.yml --ask-become-pass`. Answers are passed as JSON extra vars so booleans stay booleans.
5. Optional: `generate_ssh_key`, then `switch_remote_to_ssh`, see [[role-ssh]].

`DOTFILES_DIR` overrides the default `~/dotfiles`.
