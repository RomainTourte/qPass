# qPass

qPass installs in QuPath the tools your organization gives your account, and nothing else.

## Install

1. In QuPath 0.6 or later, open **Extensions › Manage extensions**.
2. Click **Manage extension catalogs**, add `https://github.com/RomainTourte/qPass` and confirm.
   Once per computer.
3. Click **+** next to qPass, then restart QuPath.
4. In the qPass window, click **Sign in** and approve the code shown in QuPath.
   Your tools arrive in QuPath on their own, each with a short card that says what it does.

qPass checks for new versions of your tools once a day, when QuPath starts.
**Extensions › qPass** shows the account you are signed in with, and lets you sign out or check for updates.

## What it installs

Only modules signed by the maintainer key: qPass verifies the signature and the SHA-256 (Secure Hash Algorithm, 256 bits) checksum of each file before loading it, and refuses any other.
Which tools an account receives is decided by the platform where the account lives, not by qPass, so a new tool never needs a new version of qPass.

## Source and licence

qPass is under the GPL-3.0 (GNU General Public License version 3), like QuPath, see `LICENSE`.
Each release carries its complete source code (`qpass-<version>-sources.zip`).
