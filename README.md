# Six releases

Prebuilt binaries of Six, a build system and package manager, for use in CI.

Each release holds `six-x86_64-linux`, a static Linux executable, and
`SHA256SUMS`. The release notes name the Six commit it was built from. There is
no ARM64, macOS or Windows binary.

## Install in CI

Pin both the release tag and the checksum, so a replaced file fails the job:

```sh
tag=TAG
sha256=CHECKSUM
curl -fsSL --retry 3 -o six \
  "https://github.com/PetalNet/six-releases/releases/download/$tag/six-x86_64-linux"
echo "$sha256  six" | sha256sum -c
sudo install -m 755 six /usr/local/bin/six
```

Six runs actions in a sandbox and needs these on the machine: Bash, bubblewrap
(`bwrap`), curl, GNU tar, xz, zstd, coreutils and `flock`. The machine must
allow unprivileged user namespaces.

Then run `six build GROUP` in a repository with a `plan.roc`.
