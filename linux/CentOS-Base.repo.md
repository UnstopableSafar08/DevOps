# CentOS 7 Base Repo Fix

Restores `yum` on CentOS 7.9 hosts by pointing the OS repos (`base`, `updates`,
`extras`) at the vault. CentOS 7 reached end of life on **June 30, 2024**, so
`mirrorlist.centos.org` and the regular mirrors no longer serve packages.

> **Warning:** CentOS 7 receives no security updates. Use this as a stopgap or
> for a temporary clone. The real replacement should be EL9 x86_64 (Rocky,
> AlmaLinux, Oracle Linux or RHEL 9).

## Hosts

| Host          | OS release      | Running kernel               |
|---------------|-----------------|------------------------------|
| `jenkin`      | CentOS 7.9.2009 | 3.10.0-1160.88.1.el7.x86_64  |
| `dev-jenkins` | CentOS 7.9.2009 | 3.10.0-1062.9.1.el7.x86_64   |

Architecture: `x86_64`.

## Option A: patch the existing file (quick)

Run as root. Backs up the repo files, disables `mirrorlist`, and pins
`baseurl` to the 7.9.2009 vault tree.

```bash
mkdir -p /root/repo-backup && cp -a /etc/yum.repos.d/CentOS-*.repo /root/repo-backup/

sed -i \
  -e 's|^mirrorlist=|#mirrorlist=|g' \
  -e 's|^#\?baseurl=http://mirror.centos.org/centos/\$releasever|baseurl=http://vault.centos.org/7.9.2009|g' \
  /etc/yum.repos.d/CentOS-Base.repo

yum clean all
yum makecache
```

## Option B: replace the file (explicit)

Save as `/etc/yum.repos.d/CentOS-Base.repo`:

```ini
[base]
name=CentOS-7.9.2009 - Base
baseurl=http://vault.centos.org/7.9.2009/os/$basearch/
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7
enabled=1

[updates]
name=CentOS-7.9.2009 - Updates
baseurl=http://vault.centos.org/7.9.2009/updates/$basearch/
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7
enabled=1

[extras]
name=CentOS-7.9.2009 - Extras
baseurl=http://vault.centos.org/7.9.2009/extras/$basearch/
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7
enabled=1

[centosplus]
name=CentOS-7.9.2009 - Plus
baseurl=http://vault.centos.org/7.9.2009/centosplus/$basearch/
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7
enabled=0
```

Then:

```bash
yum clean all
yum makecache
```

## Verify

```bash
grep -E '^\[|^baseurl|^mirrorlist' /etc/yum.repos.d/CentOS-Base.repo
yum repolist
```

Expected: `base`, `updates` and `extras` listed with package counts, every
`baseurl` pointing at `vault.centos.org/7.9.2009/...`, and no active
`mirrorlist` line.

## Update

```bash
yum update -y
reboot
uname -r    # expect 3.10.0-1160.88.1.el7.x86_64
```

Snapshot the VM before updating a production host.

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| `yum makecache` connection error | No direct internet. Point `baseurl` at an internal mirror (Artifactory/Nexus remote of the vault). |
| `Cannot find a valid baseurl for repo` | `mirrorlist` is still active or `baseurl` is commented out. Re-run the `grep` check. |
| GPG key error | Confirm `/etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7` exists: `ls /etc/pki/rpm-gpg/`. |
| Repo file reverted after a package update | Restore from `/root/repo-backup/` and re-apply. |
