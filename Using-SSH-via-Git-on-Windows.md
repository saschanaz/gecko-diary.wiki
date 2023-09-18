Pushing to try requires SSH, and somehow Git's own SSH tends to cause trouble and fails authentication.

Letting Git use `C:\WINDOWS\System32\OpenSSH\ssh.exe` works for me (which appears when you install OpenSSH client from Windows optional features), and there are two way for this:

* Setting `GIT_SSH=(path)` environment variable
* `git config core.sshCommand (path)`