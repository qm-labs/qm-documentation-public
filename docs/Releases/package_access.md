# Installing QM Software Packages

Quantum Machines distributes its software as Python packages and Ubuntu packages (`.deb`) through a
private package repository. You can get them in two ways:

- **Install with pip, uv, or apt.** Configure these tools once, and they download and install QM
  packages, and later their updates, like any other package. Set up with the
  [setup script](#set-up-with-the-setup-script-linux) on Linux, or [manually](#set-up-manually) on
  any system, then [install the packages](#install-packages).
- **Download the files directly.** Sign in to
  [packages.quantum-machines.co](https://packages.quantum-machines.co) with your token, find the
  package, and download its file. See
  [Download a file directly](#download-a-file-directly). This also lets you copy packages to a
  machine without internet access.

Each product's installation page lists the packages to install.

## Before You Begin

You need:

- **An access token.** Quantum Machines sends it to you through a one-time link. If you don't have
  one, contact [support@quantum-machines.co](mailto:support@quantum-machines.co). Treat the token
  like a password. Don't put it in a command line, a script you share, or a file you commit.
- **Outbound HTTPS (port 443)** to `repo.quantum-machines.co`. If your network uses a proxy,
  configure it for pip, uv, apt, and curl as you would for any other HTTPS site.

Python packages can be installed on Linux, macOS, and Windows. Ubuntu packages are published for
specific Ubuntu releases and architectures, which your product's installation page lists.

To see every package your token gives you access to, sign in to
[packages.quantum-machines.co](https://packages.quantum-machines.co) with your token.

## Set Up with the Setup Script (Linux)

On Linux, the setup script configures access to everything your token covers: both Python and Ubuntu
packages. Run it on each machine that needs QM packages:

```bash
curl -1sLf https://repo.quantum-machines.co/public/qm-setup/raw/versions/latest/qm-setup.sh -o qm-setup.sh
sudo bash qm-setup.sh
```

The script asks for your token without showing it, lists the repositories it found, and asks you to
confirm. It then:

- saves your token in the netrc file in your home folder (`~/.netrc`), readable only by you, where
  pip, uv and curl find it;
- adds the Python repositories to pip's system-wide configuration (`/etc/pip.conf`);
- on Ubuntu 22.04, Ubuntu 24.04 and Debian 12, adds the Ubuntu package repositories to apt, with the
  token in a file only root can read.

On a machine shared by several users, the token is saved for the user who ran the script. Each
user who needs Python packages runs the script too.

If you can't use `sudo`, run the script with `--user` instead. It writes your own pip configuration and
netrc file, so Python packages are set up for your account only. Ubuntu packages need `sudo`, so it
skips them and reports whether your token covers any:

```bash
bash qm-setup.sh --user
```

You can run the script again at any time, for example after you get access to a new product or
receive a new token. To see what it would change without changing anything, run
`sudo bash qm-setup.sh --dry-run`. To remove the setup, run `sudo bash qm-setup.sh --uninstall`. Add
`--user` and leave out `sudo` if you set up with `--user`.

Then continue with [Install packages](#install-packages).

## Set Up Manually

Use the manual setup on macOS and Windows, or if you prefer to configure each tool yourself.

### Python Packages

pip and uv both read the token from a file called a **netrc file** in your home folder.

If you already have a netrc file, add the three lines to it rather than creating a new one, and
remove any older entry for `repo.quantum-machines.co`.

=== "Linux / macOS"

    Create the file so that only you can read it, then open it in a text editor:

    ```bash
    touch ~/.netrc && chmod 600 ~/.netrc
    nano ~/.netrc
    ```

    Add these lines, with your own token, and save the file:

    ```text
    machine repo.quantum-machines.co
    login token
    password <your-token>
    ```

=== "Windows"

    On Windows the file is called `_netrc`, with no extension, and lives in your user profile folder
    (`%USERPROFILE%`, for example `C:\Users\<your-name>`).

    You can create the file yourself in that folder with any text editor, or create it and open it
    in Notepad from PowerShell:

    ```powershell
    New-Item -Path "$env:USERPROFILE\_netrc" -ItemType File
    notepad "$env:USERPROFILE\_netrc"
    ```

    If the file already exists, `New-Item` prints an error and leaves the file unchanged. You can
    ignore the error.

    Add these lines, with your own token, and save the file:

    ```text
    machine repo.quantum-machines.co
    login token
    password <your-token>
    ```

    Notepad adds `.txt` to the name unless you set **Save as type** to **All Files**. To check, run
    `Get-ChildItem "$env:USERPROFILE\_netrc*"`. If you see `_netrc.txt`, rename it to `_netrc`.

If you use pip, add the repository as an additional index for your user. Replace `<repository>`
with your product's repository name:

```bash
pip config set --user global.extra-index-url https://repo.quantum-machines.co/basic/<repository>/python/simple/
```

uv needs no further setup here. You add the repository to each uv project, as shown in
[Install packages](#install-packages).

### Ubuntu Packages

Replace `<repository>` with your product's repository name, and `jammy` with your Ubuntu release's
codename if your product's installation page lists a different one.

1. Save your token in a file that only root can read:

    ```bash
    sudo install -m 600 /dev/null /etc/apt/auth.conf.d/quantum-machines.conf
    sudo nano /etc/apt/auth.conf.d/quantum-machines.conf
    ```

    Add these lines, with your own token, and save the file:

    ```text
    machine repo.quantum-machines.co
    login token
    password <your-token>
    ```

2. Download the repository's signing key, using the same file for the credentials:

    ```bash
    sudo curl -1sLf --netrc-file /etc/apt/auth.conf.d/quantum-machines.conf \
        https://repo.quantum-machines.co/basic/<repository>/gpg.key \
      | sudo gpg --dearmor --yes -o /usr/share/keyrings/quantum-machines-<repository>.gpg
    ```

3. Add the repository to apt:

    ```bash
    echo "deb [signed-by=/usr/share/keyrings/quantum-machines-<repository>.gpg] https://repo.quantum-machines.co/basic/<repository>/deb/ubuntu jammy main" \
      | sudo tee /etc/apt/sources.list.d/quantum-machines-<repository>.list
    ```

## Install Packages

Install the packages your product's installation page lists.

### Ubuntu Packages

```bash
sudo apt update
sudo apt install <package>
```

### Python Packages with `pip`

Install with the version your product's installation page gives:

```bash
pip install <package>==<version>
```

!!! warning "Always install with the QM index configured, and pin the version"
    pip treats PyPI and the QM repository as equal and installs the highest version it finds in
    either. PyPI can contain unrelated packages with the same name as a QM package. Pinning the
    version, or using uv as described below, makes sure you get the QM package.

#### Download for Another Machine

To install on a machine without internet access, download the package and its dependencies on a
computer that has access, for the target machine's system and Python version:

```bash
pip download <package>==<version> -d ./wheels \
    --only-binary=:all: --python-version <target-python-version> \
    --platform <tag> [--platform <tag> ...]
```

pip only accepts packages built for one of the `--platform` tags you list. For Linux it does not add
older compatible tags on its own, so list all of them:

| Target machine | `--platform` tags |
|---|---|
| Linux x86_64 (Ubuntu 22.04 or later) | `manylinux_2_35_x86_64` `manylinux_2_17_x86_64` `manylinux2014_x86_64` `linux_x86_64` |
| Linux ARM64 (Ubuntu 22.04 or later) | `manylinux_2_35_aarch64` `manylinux_2_17_aarch64` `manylinux2014_aarch64` `linux_aarch64` |
| Windows x86_64 | `win_amd64` |
| macOS on Apple silicon | `macosx_14_0_arm64` |

Copy the `wheels` folder to the target machine and install from it:

```bash
pip install --no-index --find-links ./wheels <package>
```

### Python Packages with `uv`

In a uv project, add the repository as an index in `pyproject.toml`. Replace `<repository>` with
your product's repository name:

```toml
[[tool.uv.index]]
name = "quantum-machines"
url = "https://repo.quantum-machines.co/basic/<repository>/python/simple/"
```

Then add the package:

```bash
uv add <package>
```

uv checks this index first for every package. It uses PyPI only for packages that this index does
not have, such as `numpy`. Do not set `explicit = true` on the index: QM packages can depend on other
QM packages, and uv would then look for those on PyPI.

To install on a machine without internet access, download the packages with `pip download` as
described in [Download for another machine](#download-for-another-machine), then install from the
folder with `uv pip install --no-index --find-links ./wheels <package>`.

## Download a File Directly

Every package can also be downloaded as a file from the website, for example to copy it to a machine
without internet access:

1. Go to [packages.quantum-machines.co](https://packages.quantum-machines.co), click **Sign in** at
   the top right, and sign in with your token.
2. Find the package and use the download link on its page.

If you followed a direct link to a file before signing in, the site doesn't return you to it after
sign-in. Open the link again.

When a product needs several packages, its repository also has a bundle: a single zip file with all of
them, for convenience. For example, OPNIC releases from 1.1.0 are published as
`opnic-release-v<version>-<arch>-<cuda>.zip`. The product's release notes list the bundle variants.
To install on a machine without internet access, download the bundle for that machine and follow
your product's installation page.

If your product has no bundle, download each package its installation page lists. A downloaded file
doesn't include the package's dependencies. For Ubuntu packages, packages built for every
architecture end in `_all.deb`; otherwise pick the file for the target machine, `_amd64.deb` for
x86_64 or `_arm64.deb` for ARM64. Copy the `.deb` files to the target machine and install them
together:

```bash
sudo apt install ./*.deb
```

## When You Receive a New Token

Your token can be replaced, for example after a security review. The old token stops working
immediately. To switch to the new one:

- **If you used the setup script:** run it again and enter the new token.
- **If you set up manually:** replace the `password` line in your netrc file (`~/.netrc`, or
  `_netrc` on Windows) and, for Ubuntu packages, in
  `/etc/apt/auth.conf.d/quantum-machines.conf`.

Nothing you already installed is affected.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `401 Unauthorized` from pip, uv, apt, or curl | The tool didn't find your token, or the token is no longer valid. Check that the netrc file is named and placed as shown above (`_netrc` without `.txt` on Windows), that `machine` is exactly `repo.quantum-machines.co`, and that the token is the current one. |
| `404 Not Found`, or pip or uv can't find a package | The package isn't in a repository your token gives you access to. Check the repository name, and sign in to [packages.quantum-machines.co](https://packages.quantum-machines.co) to see what you can access. |
| pip installs an unexpected, unrelated package | The QM index isn't configured, so pip took a package with the same name from PyPI. Configure the index as shown above and pin the version. |
| `apt update` reports `NO_PUBKEY` or that the repository is not signed | The signing key is missing. Run the setup script again, or repeat step 2 of the manual Ubuntu setup. |

For anything else, contact [support@quantum-machines.co](mailto:support@quantum-machines.co).
