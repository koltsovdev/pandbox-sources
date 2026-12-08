# Pandbox corresponding source

This index maps binary packages in Pandbox v0.1.0 and v0.1.1 to their corresponding source.

## v0.1.0 source archives

| Distribution | Asset | Bytes | SHA-256 |
|---|---|---:|---|
| alpine | [pandbox-sources-v0.1.0-alpine.tar.gz](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) | 136727204 | `be1f9dd6f351780f40d0858ee6e29fcc945a2d45af1ce92ec6be9a77c93f1f71` |
| debian | [pandbox-sources-v0.1.0-debian.tar.gz](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) | 318518637 | `9585cbf6b036a1a7b931b9fc92f91515c3cb867f863e14b3710ee6a827ae99bf` |
| debian (GnuTLS) | [pandbox-sources-gnutls28-3.7.9-2-deb12u6.tar.gz](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-gnutls28-3.7.9-2-deb12u6.tar.gz) | 6513797 | `19e8d571a368bbf71b05df35a149dfcd0617e40df7adc59569dc575722dbfe15` |
| debian (libgcrypt20) | [pandbox-sources-libgcrypt20-1.10.1-3.tar.gz](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-libgcrypt20-1.10.1-3.tar.gz) | 3820886 | `70e724fe15d0dfed4852939b14c47dfa28e3d82c3b39413d527a6f6bc3af6483` |
| debian (publicsuffix) | [pandbox-sources-publicsuffix-20230209.2326-1.tar.gz](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-publicsuffix-20230209.2326-1.tar.gz) | 129528 | `ccf5d3472bd15932afa6d001447fe12094675ea1baf5d4bc77646dcb1f634855` |

Each archive contains its own file manifest with upstream URLs and checksums.
Each Debian directory contains the matching .dsc and every source archive named by it.
Each Alpine directory contains the exact pinned recipe files and the checksum-verified distfiles.
The Alpine archive also includes the MPL-covered Ada and CA certificate inputs.

## [v0.1.1 source archives and notices](https://github.com/koltsovdev/pandbox-sources/releases/tag/v0.1.1)

| Distribution | Asset | Bytes | SHA-256 |
|---|---|---:|---|
| alpine | [pandbox-sources-v0.1.1-alpine.tar.gz](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.1/pandbox-sources-v0.1.1-alpine.tar.gz) | 136727204 | `be1f9dd6f351780f40d0858ee6e29fcc945a2d45af1ce92ec6be9a77c93f1f71` |
| debian | [pandbox-sources-v0.1.1-debian.tar.gz](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.1/pandbox-sources-v0.1.1-debian.tar.gz) | 318518637 | `9585cbf6b036a1a7b931b9fc92f91515c3cb867f863e14b3710ee6a827ae99bf` |
| debian (GnuTLS) | [pandbox-sources-gnutls28-3.7.9-2-deb12u6.tar.gz](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.1/pandbox-sources-gnutls28-3.7.9-2-deb12u6.tar.gz) | 6513797 | `19e8d571a368bbf71b05df35a149dfcd0617e40df7adc59569dc575722dbfe15` |
| debian (libgcrypt20) | [pandbox-sources-libgcrypt20-1.10.1-3.tar.gz](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.1/pandbox-sources-libgcrypt20-1.10.1-3.tar.gz) | 3820886 | `70e724fe15d0dfed4852939b14c47dfa28e3d82c3b39413d527a6f6bc3af6483` |
| debian (publicsuffix) | [pandbox-sources-publicsuffix-20230209.2326-1.tar.gz](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.1/pandbox-sources-publicsuffix-20230209.2326-1.tar.gz) | 129528 | `ccf5d3472bd15932afa6d001447fe12094675ea1baf5d4bc77646dcb1f634855` |

The binary-to-source tables below apply to both releases.
For v0.1.1, use the corresponding v0.1.1 archive above and the listed member
directory. For libgnutls30 on either architecture, use the separate v0.1.1
GnuTLS archive. For libgcrypt20 on either architecture, use the separate
libgcrypt20 archive of the same release.
The libpsl5 rows do not point to libpsl's own source: they point to the Public Suffix List that libpsl5 0.21.2-1 carries compiled in, Debian source publicsuffix 20230209.2326-1 under the Mozilla Public License 2.0, in the separate publicsuffix archive of the same release.
The manifest digests below identify v0.1.0. The audited
v0.1.1 digests will be listed before the images are published.
The eight v0.1.1 image notices are available on the linked release.

## manager on linux/amd64

Manifest digest `sha256:4ef51242fb95155db9801fe4be901315b324a33bbef77b7213f2d929a613f3c2`
- v0.1.1 manifest digest `sha256:7d6e9885eb7a40da2e27c901c3fa68ca6b10d8cff2cef8d9e7689da3ac6d1194`

| Binary package | Binary version | Source package | Exact source version | Layer | Asset and member directory |
|---|---|---|---|---|---|
| base-files | 12.4+deb12u15 | base-files | 12.4+deb12u15 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/base-files/12.4+deb12u15/` |
| ca-certificates | 20250419~deb12u1 | ca-certificates | 20250419~deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/ca-certificates/20250419~deb12u1/` |
| netbase | 6.4 | netbase | 6.4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/netbase/6.4/` |

## sandbox_base on linux/amd64

Manifest digest `sha256:ac1c7d493c1d2cf9e9ae014651d3e1d4494e3a8cc1adc553ac25bb27b80a3ae2`
- v0.1.1 manifest digest `sha256:a7dbe67842439d4f7f28c24c10f218c063914fcdf090a94e1c31c1bc29d81374`

| Binary package | Binary version | Source package | Exact source version | Layer | Asset and member directory |
|---|---|---|---|---|---|
| adduser | 3.134 | adduser | 3.134 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/adduser/3.134/` |
| apt | 2.6.1 | apt | 2.6.1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/apt/2.6.1/` |
| base-files | 12.4+deb12u13 | base-files | 12.4+deb12u13 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/base-files/12.4+deb12u13/` |
| base-passwd | 3.6.1 | base-passwd | 3.6.1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/base-passwd/3.6.1/` |
| bash | 5.2.15-2+b10 | bash | 5.2.15-2 | Lower layer | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/bash/5.2.15-2/` |
| bash | 5.2.15-2+b13 | bash | 5.2.15-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/bash/5.2.15-2/` |
| bsdutils | 1:2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| bubblewrap | 0.8.0-2+deb12u1 | bubblewrap | 0.8.0-2+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/bubblewrap/0.8.0-2+deb12u1/` |
| ca-certificates | 20250419~deb12u2 | ca-certificates | 20250419~deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/ca-certificates/20250419~deb12u2/` |
| coreutils | 9.1-1 | coreutils | 9.1-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/coreutils/9.1-1/` |
| curl | 7.88.1-10+deb12u15 | curl | 7.88.1-10+deb12u15 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/curl/7.88.1-10+deb12u15/` |
| dash | 0.5.12-2 | dash | 0.5.12-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/dash/0.5.12-2/` |
| debian-archive-keyring | 2023.3+deb12u2 | debian-archive-keyring | 2023.3+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/debian-archive-keyring/2023.3+deb12u2/` |
| debianutils | 5.7-0.5~deb12u1 | debianutils | 5.7-0.5~deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/debianutils/5.7-0.5~deb12u1/` |
| diffutils | 1:3.8-4 | diffutils | 1:3.8-4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/diffutils/1%3A3.8-4/` |
| dpkg | 1.21.22 | dpkg | 1.21.22 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/dpkg/1.21.22/` |
| e2fsprogs | 1.47.0-2+b2 | e2fsprogs | 1.47.0-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/e2fsprogs/1.47.0-2/` |
| findutils | 4.9.0-4 | findutils | 4.9.0-4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/findutils/4.9.0-4/` |
| gcc-12-base | 12.2.0-14+deb12u1 | gcc-12 | 12.2.0-14+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gcc-12/12.2.0-14+deb12u1/` |
| git | 1:2.39.5-0+deb12u3 | git | 1:2.39.5-0+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/git/1%3A2.39.5-0+deb12u3/` |
| git-man | 1:2.39.5-0+deb12u3 | git | 1:2.39.5-0+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/git/1%3A2.39.5-0+deb12u3/` |
| gpgv | 2.2.40-1.1+deb12u2 | gnupg2 | 2.2.40-1.1+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gnupg2/2.2.40-1.1+deb12u2/` |
| grep | 3.8-5 | grep | 3.8-5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/grep/3.8-5/` |
| gzip | 1.12-1 | gzip | 1.12-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gzip/1.12-1/` |
| hostname | 3.23+nmu1 | hostname | 3.23+nmu1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/hostname/3.23+nmu1/` |
| init-system-helpers | 1.65.2+deb12u1 | init-system-helpers | 1.65.2+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/init-system-helpers/1.65.2+deb12u1/` |
| less | 590-2.1~deb12u2 | less | 590-2.1~deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/less/590-2.1~deb12u2/` |
| libacl1 | 2.3.1-3 | acl | 2.3.1-3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/acl/2.3.1-3/` |
| libapt-pkg6.0 | 2.6.1 | apt | 2.6.1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/apt/2.6.1/` |
| libattr1 | 1:2.5.1-4 | attr | 1:2.5.1-4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/attr/1%3A2.5.1-4/` |
| libaudit-common | 1:3.0.9-1 | audit | 1:3.0.9-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/audit/1%3A3.0.9-1/` |
| libaudit1 | 1:3.0.9-1 | audit | 1:3.0.9-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/audit/1%3A3.0.9-1/` |
| libblkid1 | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| libbz2-1.0 | 1.0.8-5+b1 | bzip2 | 1.0.8-5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/bzip2/1.0.8-5/` |
| libc-bin | 2.36-9+deb12u13 | glibc | 2.36-9+deb12u13 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/glibc/2.36-9+deb12u13/` |
| libc6 | 2.36-9+deb12u13 | glibc | 2.36-9+deb12u13 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/glibc/2.36-9+deb12u13/` |
| libcap-ng0 | 0.8.3-1+b3 | libcap-ng | 0.8.3-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libcap-ng/0.8.3-1/` |
| libcap2 | 1:2.66-4+deb12u2+b2 | libcap2 | 1:2.66-4+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libcap2/1%3A2.66-4+deb12u2/` |
| libcom-err2 | 1.47.0-2+b2 | e2fsprogs | 1.47.0-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/e2fsprogs/1.47.0-2/` |
| libcrypt1 | 1:4.4.33-2 | libxcrypt | 1:4.4.33-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libxcrypt/1%3A4.4.33-2/` |
| libcurl3-gnutls | 7.88.1-10+deb12u15 | curl | 7.88.1-10+deb12u15 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/curl/7.88.1-10+deb12u15/` |
| libcurl4 | 7.88.1-10+deb12u15 | curl | 7.88.1-10+deb12u15 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/curl/7.88.1-10+deb12u15/` |
| libdb5.3 | 5.3.28+dfsg2-1 | db5.3 | 5.3.28+dfsg2-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/db5.3/5.3.28+dfsg2-1/` |
| libdebconfclient0 | 0.270 | cdebconf | 0.270 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/cdebconf/0.270/` |
| liberror-perl | 0.17029-2 | liberror-perl | 0.17029-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/liberror-perl/0.17029-2/` |
| libevent-core-2.1-7 | 2.1.12-stable-8+deb12u1 | libevent | 2.1.12-stable-8+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libevent/2.1.12-stable-8+deb12u1/` |
| libext2fs2 | 1.47.0-2+b2 | e2fsprogs | 1.47.0-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/e2fsprogs/1.47.0-2/` |
| libffi8 | 3.4.4-1 | libffi | 3.4.4-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libffi/3.4.4-1/` |
| libgcc-s1 | 12.2.0-14+deb12u1 | gcc-12 | 12.2.0-14+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gcc-12/12.2.0-14+deb12u1/` |
| libgcrypt20 | 1.10.1-3 | libgcrypt20 | 1.10.1-3 | Merged filesystem | [debian (libgcrypt20)](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-libgcrypt20-1.10.1-3.tar.gz) `debian/libgcrypt20/1.10.1-3/` |
| libgdbm-compat4 | 1.23-3 | gdbm | 1.23-3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gdbm/1.23-3/` |
| libgdbm6 | 1.23-3 | gdbm | 1.23-3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gdbm/1.23-3/` |
| libgmp10 | 2:6.2.1+dfsg1-1.1 | gmp | 2:6.2.1+dfsg1-1.1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gmp/2%3A6.2.1+dfsg1-1.1/` |
| libgnutls30 | 3.7.9-2+deb12u6 | gnutls28 | 3.7.9-2+deb12u6 | Merged filesystem | [debian (GnuTLS)](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-gnutls28-3.7.9-2-deb12u6.tar.gz) `debian/gnutls28/3.7.9-2+deb12u6/` |
| libgpg-error0 | 1.46-1 | libgpg-error | 1.46-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libgpg-error/1.46-1/` |
| libgpm2 | 1.20.7-10+b1 | gpm | 1.20.7-10 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gpm/1.20.7-10/` |
| libgssapi-krb5-2 | 1.20.1-2+deb12u5 | krb5 | 1.20.1-2+deb12u5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/krb5/1.20.1-2+deb12u5/` |
| libhogweed6 | 3.8.1-2 | nettle | 3.8.1-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/nettle/3.8.1-2/` |
| libidn2-0 | 2.3.3-1+b1 | libidn2 | 2.3.3-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libidn2/2.3.3-1/` |
| libk5crypto3 | 1.20.1-2+deb12u5 | krb5 | 1.20.1-2+deb12u5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/krb5/1.20.1-2+deb12u5/` |
| libkeyutils1 | 1.6.3-2 | keyutils | 1.6.3-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/keyutils/1.6.3-2/` |
| libkrb5-3 | 1.20.1-2+deb12u5 | krb5 | 1.20.1-2+deb12u5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/krb5/1.20.1-2+deb12u5/` |
| libkrb5support0 | 1.20.1-2+deb12u5 | krb5 | 1.20.1-2+deb12u5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/krb5/1.20.1-2+deb12u5/` |
| libldap-2.5-0 | 2.5.13+dfsg-5 | openldap | 2.5.13+dfsg-5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/openldap/2.5.13+dfsg-5/` |
| liblz4-1 | 1.9.4-1 | lz4 | 1.9.4-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/lz4/1.9.4-1/` |
| liblzma5 | 5.4.1-1 | xz-utils | 5.4.1-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/xz-utils/5.4.1-1/` |
| libmount1 | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| libnettle8 | 3.8.1-2 | nettle | 3.8.1-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/nettle/3.8.1-2/` |
| libnghttp2-14 | 1.52.0-1+deb12u3 | nghttp2 | 1.52.0-1+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/nghttp2/1.52.0-1+deb12u3/` |
| libp11-kit0 | 0.24.1-2 | p11-kit | 0.24.1-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/p11-kit/0.24.1-2/` |
| libpam-modules | 1.5.2-6+deb12u2 | pam | 1.5.2-6+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/pam/1.5.2-6+deb12u2/` |
| libpam-modules-bin | 1.5.2-6+deb12u2 | pam | 1.5.2-6+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/pam/1.5.2-6+deb12u2/` |
| libpam-runtime | 1.5.2-6+deb12u2 | pam | 1.5.2-6+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/pam/1.5.2-6+deb12u2/` |
| libpam0g | 1.5.2-6+deb12u2 | pam | 1.5.2-6+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/pam/1.5.2-6+deb12u2/` |
| libperl5.36 | 5.36.0-7+deb12u4 | perl | 5.36.0-7+deb12u4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/perl/5.36.0-7+deb12u4/` |
| libproc2-0 | 2:4.0.2-3 | procps | 2:4.0.2-3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/procps/2%3A4.0.2-3/` |
| libpsl5 | 0.21.2-1 | publicsuffix (the Public Suffix List compiled into libpsl5) | 20230209.2326-1 | Merged filesystem | [debian (publicsuffix)](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-publicsuffix-20230209.2326-1.tar.gz) `debian/publicsuffix/20230209.2326-1/` |
| librtmp1 | 2.4+20151223.gitfa8646d.1-2+b2 | rtmpdump | 2.4+20151223.gitfa8646d.1-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/rtmpdump/2.4+20151223.gitfa8646d.1-2/` |
| libsasl2-2 | 2.1.28+dfsg-10+deb12u1 | cyrus-sasl2 | 2.1.28+dfsg-10+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/cyrus-sasl2/2.1.28+dfsg-10+deb12u1/` |
| libsasl2-modules-db | 2.1.28+dfsg-10+deb12u1 | cyrus-sasl2 | 2.1.28+dfsg-10+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/cyrus-sasl2/2.1.28+dfsg-10+deb12u1/` |
| libseccomp2 | 2.5.4-1+deb12u1 | libseccomp | 2.5.4-1+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libseccomp/2.5.4-1+deb12u1/` |
| libselinux1 | 3.4-1+b6 | libselinux | 3.4-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libselinux/3.4-1/` |
| libsemanage-common | 3.4-1 | libsemanage | 3.4-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libsemanage/3.4-1/` |
| libsemanage2 | 3.4-1+b5 | libsemanage | 3.4-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libsemanage/3.4-1/` |
| libsepol2 | 3.4-2.1 | libsepol | 3.4-2.1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libsepol/3.4-2.1/` |
| libsmartcols1 | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| libsodium23 | 1.0.18-1+deb12u1 | libsodium | 1.0.18-1+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libsodium/1.0.18-1+deb12u1/` |
| libss2 | 1.47.0-2+b2 | e2fsprogs | 1.47.0-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/e2fsprogs/1.47.0-2/` |
| libssl3 | 3.0.22-1~deb12u2 | openssl | 3.0.22-1~deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/openssl/3.0.22-1~deb12u2/` |
| libstdc++6 | 12.2.0-14+deb12u1 | gcc-12 | 12.2.0-14+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gcc-12/12.2.0-14+deb12u1/` |
| libsystemd0 | 252.39-1~deb12u1 | systemd | 252.39-1~deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/systemd/252.39-1~deb12u1/` |
| libtasn1-6 | 4.19.0-2+deb12u1 | libtasn1-6 | 4.19.0-2+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libtasn1-6/4.19.0-2+deb12u1/` |
| libudev1 | 252.39-1~deb12u1 | systemd | 252.39-1~deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/systemd/252.39-1~deb12u1/` |
| libunistring2 | 1.0-2 | libunistring | 1.0-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libunistring/1.0-2/` |
| libutempter0 | 1.2.1-3 | libutempter | 1.2.1-3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libutempter/1.2.1-3/` |
| libuuid1 | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| libxxhash0 | 0.8.1-1 | xxhash | 0.8.1-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/xxhash/0.8.1-1/` |
| libzstd1 | 1.5.4+dfsg2-5 | libzstd | 1.5.4+dfsg2-5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libzstd/1.5.4+dfsg2-5/` |
| login | 1:4.13+dfsg1-1+deb12u2 | shadow | 1:4.13+dfsg1-1+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/shadow/1%3A4.13+dfsg1-1+deb12u2/` |
| logsave | 1.47.0-2+b2 | e2fsprogs | 1.47.0-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/e2fsprogs/1.47.0-2/` |
| mawk | 1.3.4.20200120-3.1 | mawk | 1.3.4.20200120-3.1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/mawk/1.3.4.20200120-3.1/` |
| mount | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| openssl | 3.0.22-1~deb12u2 | openssl | 3.0.22-1~deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/openssl/3.0.22-1~deb12u2/` |
| passwd | 1:4.13+dfsg1-1+deb12u2 | shadow | 1:4.13+dfsg1-1+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/shadow/1%3A4.13+dfsg1-1+deb12u2/` |
| perl | 5.36.0-7+deb12u4 | perl | 5.36.0-7+deb12u4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/perl/5.36.0-7+deb12u4/` |
| perl-base | 5.36.0-7+deb12u3 | perl | 5.36.0-7+deb12u3 | Lower layer | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/perl/5.36.0-7+deb12u3/` |
| perl-base | 5.36.0-7+deb12u4 | perl | 5.36.0-7+deb12u4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/perl/5.36.0-7+deb12u4/` |
| perl-modules-5.36 | 5.36.0-7+deb12u4 | perl | 5.36.0-7+deb12u4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/perl/5.36.0-7+deb12u4/` |
| procps | 2:4.0.2-3 | procps | 2:4.0.2-3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/procps/2%3A4.0.2-3/` |
| sed | 4.9-1 | sed | 4.9-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/sed/4.9-1/` |
| sysvinit-utils | 3.06-4 | sysvinit | 3.06-4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/sysvinit/3.06-4/` |
| tar | 1.34+dfsg-1.2+deb12u1 | tar | 1.34+dfsg-1.2+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/tar/1.34+dfsg-1.2+deb12u1/` |
| usr-is-merged | 37~deb12u1 | usrmerge | 37~deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/usrmerge/37~deb12u1/` |
| util-linux | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| util-linux-extra | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| vim | 2:9.0.1378-2+deb12u2 | vim | 2:9.0.1378-2+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/vim/2%3A9.0.1378-2+deb12u2/` |
| vim-common | 2:9.0.1378-2+deb12u2 | vim | 2:9.0.1378-2+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/vim/2%3A9.0.1378-2+deb12u2/` |
| vim-runtime | 2:9.0.1378-2+deb12u2 | vim | 2:9.0.1378-2+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/vim/2%3A9.0.1378-2+deb12u2/` |

## sandbox_prerequisites on linux/amd64

Manifest digest `sha256:f5c96f83bb183b067e419a82ad1d5257ba2e1db42e3e4dce925db8180f35f643`
- v0.1.1 manifest digest `sha256:a9b4ba8415ab0b0a71d0e1965f4268ece1defa3ead14b166c13b0324e194e07f`

| Binary package | Binary version | Source package | Exact source version | Layer | Asset and member directory |
|---|---|---|---|---|---|
| adduser | 3.134 | adduser | 3.134 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/adduser/3.134/` |
| apt | 2.6.1 | apt | 2.6.1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/apt/2.6.1/` |
| base-files | 12.4+deb12u13 | base-files | 12.4+deb12u13 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/base-files/12.4+deb12u13/` |
| base-passwd | 3.6.1 | base-passwd | 3.6.1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/base-passwd/3.6.1/` |
| bash | 5.2.15-2+b10 | bash | 5.2.15-2 | Lower layer | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/bash/5.2.15-2/` |
| bash | 5.2.15-2+b13 | bash | 5.2.15-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/bash/5.2.15-2/` |
| bsdutils | 1:2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| bubblewrap | 0.8.0-2+deb12u1 | bubblewrap | 0.8.0-2+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/bubblewrap/0.8.0-2+deb12u1/` |
| ca-certificates | 20250419~deb12u2 | ca-certificates | 20250419~deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/ca-certificates/20250419~deb12u2/` |
| coreutils | 9.1-1 | coreutils | 9.1-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/coreutils/9.1-1/` |
| curl | 7.88.1-10+deb12u15 | curl | 7.88.1-10+deb12u15 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/curl/7.88.1-10+deb12u15/` |
| dash | 0.5.12-2 | dash | 0.5.12-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/dash/0.5.12-2/` |
| debian-archive-keyring | 2023.3+deb12u2 | debian-archive-keyring | 2023.3+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/debian-archive-keyring/2023.3+deb12u2/` |
| debianutils | 5.7-0.5~deb12u1 | debianutils | 5.7-0.5~deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/debianutils/5.7-0.5~deb12u1/` |
| diffutils | 1:3.8-4 | diffutils | 1:3.8-4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/diffutils/1%3A3.8-4/` |
| dpkg | 1.21.22 | dpkg | 1.21.22 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/dpkg/1.21.22/` |
| e2fsprogs | 1.47.0-2+b2 | e2fsprogs | 1.47.0-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/e2fsprogs/1.47.0-2/` |
| findutils | 4.9.0-4 | findutils | 4.9.0-4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/findutils/4.9.0-4/` |
| gcc-12-base | 12.2.0-14+deb12u1 | gcc-12 | 12.2.0-14+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gcc-12/12.2.0-14+deb12u1/` |
| git | 1:2.39.5-0+deb12u3 | git | 1:2.39.5-0+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/git/1%3A2.39.5-0+deb12u3/` |
| git-man | 1:2.39.5-0+deb12u3 | git | 1:2.39.5-0+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/git/1%3A2.39.5-0+deb12u3/` |
| gpgv | 2.2.40-1.1+deb12u2 | gnupg2 | 2.2.40-1.1+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gnupg2/2.2.40-1.1+deb12u2/` |
| grep | 3.8-5 | grep | 3.8-5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/grep/3.8-5/` |
| gzip | 1.12-1 | gzip | 1.12-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gzip/1.12-1/` |
| hostname | 3.23+nmu1 | hostname | 3.23+nmu1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/hostname/3.23+nmu1/` |
| init-system-helpers | 1.65.2+deb12u1 | init-system-helpers | 1.65.2+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/init-system-helpers/1.65.2+deb12u1/` |
| less | 590-2.1~deb12u2 | less | 590-2.1~deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/less/590-2.1~deb12u2/` |
| libacl1 | 2.3.1-3 | acl | 2.3.1-3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/acl/2.3.1-3/` |
| libapt-pkg6.0 | 2.6.1 | apt | 2.6.1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/apt/2.6.1/` |
| libattr1 | 1:2.5.1-4 | attr | 1:2.5.1-4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/attr/1%3A2.5.1-4/` |
| libaudit-common | 1:3.0.9-1 | audit | 1:3.0.9-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/audit/1%3A3.0.9-1/` |
| libaudit1 | 1:3.0.9-1 | audit | 1:3.0.9-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/audit/1%3A3.0.9-1/` |
| libblkid1 | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| libbz2-1.0 | 1.0.8-5+b1 | bzip2 | 1.0.8-5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/bzip2/1.0.8-5/` |
| libc-bin | 2.36-9+deb12u13 | glibc | 2.36-9+deb12u13 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/glibc/2.36-9+deb12u13/` |
| libc6 | 2.36-9+deb12u13 | glibc | 2.36-9+deb12u13 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/glibc/2.36-9+deb12u13/` |
| libcap-ng0 | 0.8.3-1+b3 | libcap-ng | 0.8.3-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libcap-ng/0.8.3-1/` |
| libcap2 | 1:2.66-4+deb12u2+b2 | libcap2 | 1:2.66-4+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libcap2/1%3A2.66-4+deb12u2/` |
| libcom-err2 | 1.47.0-2+b2 | e2fsprogs | 1.47.0-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/e2fsprogs/1.47.0-2/` |
| libcrypt1 | 1:4.4.33-2 | libxcrypt | 1:4.4.33-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libxcrypt/1%3A4.4.33-2/` |
| libcurl3-gnutls | 7.88.1-10+deb12u15 | curl | 7.88.1-10+deb12u15 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/curl/7.88.1-10+deb12u15/` |
| libcurl4 | 7.88.1-10+deb12u15 | curl | 7.88.1-10+deb12u15 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/curl/7.88.1-10+deb12u15/` |
| libdb5.3 | 5.3.28+dfsg2-1 | db5.3 | 5.3.28+dfsg2-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/db5.3/5.3.28+dfsg2-1/` |
| libdebconfclient0 | 0.270 | cdebconf | 0.270 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/cdebconf/0.270/` |
| liberror-perl | 0.17029-2 | liberror-perl | 0.17029-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/liberror-perl/0.17029-2/` |
| libevent-core-2.1-7 | 2.1.12-stable-8+deb12u1 | libevent | 2.1.12-stable-8+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libevent/2.1.12-stable-8+deb12u1/` |
| libext2fs2 | 1.47.0-2+b2 | e2fsprogs | 1.47.0-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/e2fsprogs/1.47.0-2/` |
| libffi8 | 3.4.4-1 | libffi | 3.4.4-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libffi/3.4.4-1/` |
| libgcc-s1 | 12.2.0-14+deb12u1 | gcc-12 | 12.2.0-14+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gcc-12/12.2.0-14+deb12u1/` |
| libgcrypt20 | 1.10.1-3 | libgcrypt20 | 1.10.1-3 | Merged filesystem | [debian (libgcrypt20)](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-libgcrypt20-1.10.1-3.tar.gz) `debian/libgcrypt20/1.10.1-3/` |
| libgdbm-compat4 | 1.23-3 | gdbm | 1.23-3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gdbm/1.23-3/` |
| libgdbm6 | 1.23-3 | gdbm | 1.23-3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gdbm/1.23-3/` |
| libgmp10 | 2:6.2.1+dfsg1-1.1 | gmp | 2:6.2.1+dfsg1-1.1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gmp/2%3A6.2.1+dfsg1-1.1/` |
| libgnutls30 | 3.7.9-2+deb12u6 | gnutls28 | 3.7.9-2+deb12u6 | Merged filesystem | [debian (GnuTLS)](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-gnutls28-3.7.9-2-deb12u6.tar.gz) `debian/gnutls28/3.7.9-2+deb12u6/` |
| libgpg-error0 | 1.46-1 | libgpg-error | 1.46-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libgpg-error/1.46-1/` |
| libgpm2 | 1.20.7-10+b1 | gpm | 1.20.7-10 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gpm/1.20.7-10/` |
| libgssapi-krb5-2 | 1.20.1-2+deb12u5 | krb5 | 1.20.1-2+deb12u5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/krb5/1.20.1-2+deb12u5/` |
| libhogweed6 | 3.8.1-2 | nettle | 3.8.1-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/nettle/3.8.1-2/` |
| libidn2-0 | 2.3.3-1+b1 | libidn2 | 2.3.3-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libidn2/2.3.3-1/` |
| libk5crypto3 | 1.20.1-2+deb12u5 | krb5 | 1.20.1-2+deb12u5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/krb5/1.20.1-2+deb12u5/` |
| libkeyutils1 | 1.6.3-2 | keyutils | 1.6.3-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/keyutils/1.6.3-2/` |
| libkrb5-3 | 1.20.1-2+deb12u5 | krb5 | 1.20.1-2+deb12u5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/krb5/1.20.1-2+deb12u5/` |
| libkrb5support0 | 1.20.1-2+deb12u5 | krb5 | 1.20.1-2+deb12u5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/krb5/1.20.1-2+deb12u5/` |
| libldap-2.5-0 | 2.5.13+dfsg-5 | openldap | 2.5.13+dfsg-5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/openldap/2.5.13+dfsg-5/` |
| liblz4-1 | 1.9.4-1 | lz4 | 1.9.4-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/lz4/1.9.4-1/` |
| liblzma5 | 5.4.1-1 | xz-utils | 5.4.1-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/xz-utils/5.4.1-1/` |
| libmount1 | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| libnettle8 | 3.8.1-2 | nettle | 3.8.1-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/nettle/3.8.1-2/` |
| libnghttp2-14 | 1.52.0-1+deb12u3 | nghttp2 | 1.52.0-1+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/nghttp2/1.52.0-1+deb12u3/` |
| libp11-kit0 | 0.24.1-2 | p11-kit | 0.24.1-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/p11-kit/0.24.1-2/` |
| libpam-modules | 1.5.2-6+deb12u2 | pam | 1.5.2-6+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/pam/1.5.2-6+deb12u2/` |
| libpam-modules-bin | 1.5.2-6+deb12u2 | pam | 1.5.2-6+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/pam/1.5.2-6+deb12u2/` |
| libpam-runtime | 1.5.2-6+deb12u2 | pam | 1.5.2-6+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/pam/1.5.2-6+deb12u2/` |
| libpam0g | 1.5.2-6+deb12u2 | pam | 1.5.2-6+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/pam/1.5.2-6+deb12u2/` |
| libperl5.36 | 5.36.0-7+deb12u4 | perl | 5.36.0-7+deb12u4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/perl/5.36.0-7+deb12u4/` |
| libproc2-0 | 2:4.0.2-3 | procps | 2:4.0.2-3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/procps/2%3A4.0.2-3/` |
| libpsl5 | 0.21.2-1 | publicsuffix (the Public Suffix List compiled into libpsl5) | 20230209.2326-1 | Merged filesystem | [debian (publicsuffix)](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-publicsuffix-20230209.2326-1.tar.gz) `debian/publicsuffix/20230209.2326-1/` |
| librtmp1 | 2.4+20151223.gitfa8646d.1-2+b2 | rtmpdump | 2.4+20151223.gitfa8646d.1-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/rtmpdump/2.4+20151223.gitfa8646d.1-2/` |
| libsasl2-2 | 2.1.28+dfsg-10+deb12u1 | cyrus-sasl2 | 2.1.28+dfsg-10+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/cyrus-sasl2/2.1.28+dfsg-10+deb12u1/` |
| libsasl2-modules-db | 2.1.28+dfsg-10+deb12u1 | cyrus-sasl2 | 2.1.28+dfsg-10+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/cyrus-sasl2/2.1.28+dfsg-10+deb12u1/` |
| libseccomp2 | 2.5.4-1+deb12u1 | libseccomp | 2.5.4-1+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libseccomp/2.5.4-1+deb12u1/` |
| libselinux1 | 3.4-1+b6 | libselinux | 3.4-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libselinux/3.4-1/` |
| libsemanage-common | 3.4-1 | libsemanage | 3.4-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libsemanage/3.4-1/` |
| libsemanage2 | 3.4-1+b5 | libsemanage | 3.4-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libsemanage/3.4-1/` |
| libsepol2 | 3.4-2.1 | libsepol | 3.4-2.1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libsepol/3.4-2.1/` |
| libsmartcols1 | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| libsodium23 | 1.0.18-1+deb12u1 | libsodium | 1.0.18-1+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libsodium/1.0.18-1+deb12u1/` |
| libss2 | 1.47.0-2+b2 | e2fsprogs | 1.47.0-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/e2fsprogs/1.47.0-2/` |
| libssl3 | 3.0.22-1~deb12u2 | openssl | 3.0.22-1~deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/openssl/3.0.22-1~deb12u2/` |
| libstdc++6 | 12.2.0-14+deb12u1 | gcc-12 | 12.2.0-14+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gcc-12/12.2.0-14+deb12u1/` |
| libsystemd0 | 252.39-1~deb12u1 | systemd | 252.39-1~deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/systemd/252.39-1~deb12u1/` |
| libtasn1-6 | 4.19.0-2+deb12u1 | libtasn1-6 | 4.19.0-2+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libtasn1-6/4.19.0-2+deb12u1/` |
| libudev1 | 252.39-1~deb12u1 | systemd | 252.39-1~deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/systemd/252.39-1~deb12u1/` |
| libunistring2 | 1.0-2 | libunistring | 1.0-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libunistring/1.0-2/` |
| libutempter0 | 1.2.1-3 | libutempter | 1.2.1-3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libutempter/1.2.1-3/` |
| libuuid1 | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| libxxhash0 | 0.8.1-1 | xxhash | 0.8.1-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/xxhash/0.8.1-1/` |
| libzstd1 | 1.5.4+dfsg2-5 | libzstd | 1.5.4+dfsg2-5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libzstd/1.5.4+dfsg2-5/` |
| login | 1:4.13+dfsg1-1+deb12u2 | shadow | 1:4.13+dfsg1-1+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/shadow/1%3A4.13+dfsg1-1+deb12u2/` |
| logsave | 1.47.0-2+b2 | e2fsprogs | 1.47.0-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/e2fsprogs/1.47.0-2/` |
| mawk | 1.3.4.20200120-3.1 | mawk | 1.3.4.20200120-3.1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/mawk/1.3.4.20200120-3.1/` |
| mount | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| openssl | 3.0.22-1~deb12u2 | openssl | 3.0.22-1~deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/openssl/3.0.22-1~deb12u2/` |
| passwd | 1:4.13+dfsg1-1+deb12u2 | shadow | 1:4.13+dfsg1-1+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/shadow/1%3A4.13+dfsg1-1+deb12u2/` |
| perl | 5.36.0-7+deb12u4 | perl | 5.36.0-7+deb12u4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/perl/5.36.0-7+deb12u4/` |
| perl-base | 5.36.0-7+deb12u3 | perl | 5.36.0-7+deb12u3 | Lower layer | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/perl/5.36.0-7+deb12u3/` |
| perl-base | 5.36.0-7+deb12u4 | perl | 5.36.0-7+deb12u4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/perl/5.36.0-7+deb12u4/` |
| perl-modules-5.36 | 5.36.0-7+deb12u4 | perl | 5.36.0-7+deb12u4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/perl/5.36.0-7+deb12u4/` |
| procps | 2:4.0.2-3 | procps | 2:4.0.2-3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/procps/2%3A4.0.2-3/` |
| sed | 4.9-1 | sed | 4.9-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/sed/4.9-1/` |
| sysvinit-utils | 3.06-4 | sysvinit | 3.06-4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/sysvinit/3.06-4/` |
| tar | 1.34+dfsg-1.2+deb12u1 | tar | 1.34+dfsg-1.2+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/tar/1.34+dfsg-1.2+deb12u1/` |
| usr-is-merged | 37~deb12u1 | usrmerge | 37~deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/usrmerge/37~deb12u1/` |
| util-linux | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| util-linux-extra | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| vim | 2:9.0.1378-2+deb12u2 | vim | 2:9.0.1378-2+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/vim/2%3A9.0.1378-2+deb12u2/` |
| vim-common | 2:9.0.1378-2+deb12u2 | vim | 2:9.0.1378-2+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/vim/2%3A9.0.1378-2+deb12u2/` |
| vim-runtime | 2:9.0.1378-2+deb12u2 | vim | 2:9.0.1378-2+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/vim/2%3A9.0.1378-2+deb12u2/` |

## tool_worker on linux/amd64

Manifest digest `sha256:5e4707e201510d203e7468e782f83d63f0959dea4a3d951ca12ecee53e215f6f`
- v0.1.1 manifest digest `sha256:0f80355d689d1f725314c9376645c1a9a0bdfb2bacd1303995dc1dc6556ecb01`

| Binary package | Binary version | Source package | Exact source version | Layer | Asset and member directory |
|---|---|---|---|---|---|
| ada-libs | 4.0.0-r0 | ada | 4.0.0-r0 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/ada/4.0.0-r0/` |
| alpine-baselayout | 3.7.2-r1 | alpine-baselayout | 3.7.2-r1 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/alpine-baselayout/3.7.2-r1/` |
| alpine-baselayout-data | 3.7.2-r1 | alpine-baselayout | 3.7.2-r1 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/alpine-baselayout/3.7.2-r1/` |
| apk-tools | 3.0.8-r0 | apk-tools | 3.0.8-r0 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/apk-tools/3.0.8-r0/` |
| bash | 5.3.9-r1 | bash | 5.3.9-r1 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/bash/5.3.9-r1/` |
| busybox | 1.37.0-r31 | busybox | 1.37.0-r31 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/busybox/1.37.0-r31/` |
| busybox-binsh | 1.37.0-r31 | busybox | 1.37.0-r31 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/busybox/1.37.0-r31/` |
| ca-certificates | 20260909-r0 | ca-certificates | 20260909-r0 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/ca-certificates/20260909-r0/` |
| ca-certificates-bundle | 20260909-r0 | ca-certificates | 20260909-r0 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/ca-certificates/20260909-r0/` |
| git | 2.54.0-r0 | git | 2.54.0-r0 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/git/2.54.0-r0/` |
| git-init-template | 2.54.0-r0 | git | 2.54.0-r0 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/git/2.54.0-r0/` |
| libapk | 3.0.8-r0 | apk-tools | 3.0.8-r0 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/apk-tools/3.0.8-r0/` |
| libgcc | 15.2.0-r5 | gcc | 15.2.0-r5 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/gcc/15.2.0-r5/` |
| libidn2 | 2.3.8-r0 | libidn2 | 2.3.8-r0 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/libidn2/2.3.8-r0/` |
| libstdc++ | 15.2.0-r5 | gcc | 15.2.0-r5 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/gcc/15.2.0-r5/` |
| libunistring | 1.4.2-r0 | libunistring | 1.4.2-r0 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/libunistring/1.4.2-r0/` |
| musl-utils | 1.2.6-r2 | musl | 1.2.6-r2 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/musl/1.2.6-r2/` |
| readline | 8.3.3-r1 | readline | 8.3.3-r1 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/readline/8.3.3-r1/` |
| scanelf | 1.3.9-r1 | pax-utils | 1.3.9-r1 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/pax-utils/1.3.9-r1/` |
| ssl_client | 1.37.0-r31 | busybox | 1.37.0-r31 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/busybox/1.37.0-r31/` |
| zstd-libs | 1.5.7-r2 | zstd | 1.5.7-r2 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/zstd/1.5.7-r2/` |

## manager on linux/arm64

Manifest digest `sha256:1b1beff7189d278f5c88c013853800c824f2cb328f61f743ff2c175fe64face5`
- v0.1.1 manifest digest `sha256:e440b284bc36432e5a4fa8c6901ef4bb04bcc7be8e081efab4b8bcec3a7c8a6e`

| Binary package | Binary version | Source package | Exact source version | Layer | Asset and member directory |
|---|---|---|---|---|---|
| base-files | 12.4+deb12u15 | base-files | 12.4+deb12u15 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/base-files/12.4+deb12u15/` |
| ca-certificates | 20250419~deb12u1 | ca-certificates | 20250419~deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/ca-certificates/20250419~deb12u1/` |
| netbase | 6.4 | netbase | 6.4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/netbase/6.4/` |

## sandbox_base on linux/arm64

Manifest digest `sha256:67ff00218b0d1d45ea6836800e272e237168afd557ed3626ad49930002a0a66a`
- v0.1.1 manifest digest `sha256:9ab67c3fac47665125babb56289b4e75582fef94109c84313a27837987ef2e8a`

| Binary package | Binary version | Source package | Exact source version | Layer | Asset and member directory |
|---|---|---|---|---|---|
| adduser | 3.134 | adduser | 3.134 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/adduser/3.134/` |
| apt | 2.6.1 | apt | 2.6.1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/apt/2.6.1/` |
| base-files | 12.4+deb12u13 | base-files | 12.4+deb12u13 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/base-files/12.4+deb12u13/` |
| base-passwd | 3.6.1 | base-passwd | 3.6.1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/base-passwd/3.6.1/` |
| bash | 5.2.15-2+b10 | bash | 5.2.15-2 | Lower layer | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/bash/5.2.15-2/` |
| bash | 5.2.15-2+b13 | bash | 5.2.15-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/bash/5.2.15-2/` |
| bsdutils | 1:2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| bubblewrap | 0.8.0-2+deb12u1 | bubblewrap | 0.8.0-2+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/bubblewrap/0.8.0-2+deb12u1/` |
| ca-certificates | 20250419~deb12u2 | ca-certificates | 20250419~deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/ca-certificates/20250419~deb12u2/` |
| coreutils | 9.1-1 | coreutils | 9.1-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/coreutils/9.1-1/` |
| curl | 7.88.1-10+deb12u15 | curl | 7.88.1-10+deb12u15 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/curl/7.88.1-10+deb12u15/` |
| dash | 0.5.12-2 | dash | 0.5.12-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/dash/0.5.12-2/` |
| debian-archive-keyring | 2023.3+deb12u2 | debian-archive-keyring | 2023.3+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/debian-archive-keyring/2023.3+deb12u2/` |
| debianutils | 5.7-0.5~deb12u1 | debianutils | 5.7-0.5~deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/debianutils/5.7-0.5~deb12u1/` |
| diffutils | 1:3.8-4 | diffutils | 1:3.8-4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/diffutils/1%3A3.8-4/` |
| dpkg | 1.21.22 | dpkg | 1.21.22 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/dpkg/1.21.22/` |
| e2fsprogs | 1.47.0-2+b2 | e2fsprogs | 1.47.0-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/e2fsprogs/1.47.0-2/` |
| findutils | 4.9.0-4 | findutils | 4.9.0-4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/findutils/4.9.0-4/` |
| gcc-12-base | 12.2.0-14+deb12u1 | gcc-12 | 12.2.0-14+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gcc-12/12.2.0-14+deb12u1/` |
| git | 1:2.39.5-0+deb12u3 | git | 1:2.39.5-0+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/git/1%3A2.39.5-0+deb12u3/` |
| git-man | 1:2.39.5-0+deb12u3 | git | 1:2.39.5-0+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/git/1%3A2.39.5-0+deb12u3/` |
| gpgv | 2.2.40-1.1+deb12u2 | gnupg2 | 2.2.40-1.1+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gnupg2/2.2.40-1.1+deb12u2/` |
| grep | 3.8-5 | grep | 3.8-5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/grep/3.8-5/` |
| gzip | 1.12-1 | gzip | 1.12-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gzip/1.12-1/` |
| hostname | 3.23+nmu1 | hostname | 3.23+nmu1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/hostname/3.23+nmu1/` |
| init-system-helpers | 1.65.2+deb12u1 | init-system-helpers | 1.65.2+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/init-system-helpers/1.65.2+deb12u1/` |
| less | 590-2.1~deb12u2 | less | 590-2.1~deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/less/590-2.1~deb12u2/` |
| libacl1 | 2.3.1-3 | acl | 2.3.1-3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/acl/2.3.1-3/` |
| libapt-pkg6.0 | 2.6.1 | apt | 2.6.1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/apt/2.6.1/` |
| libattr1 | 1:2.5.1-4 | attr | 1:2.5.1-4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/attr/1%3A2.5.1-4/` |
| libaudit-common | 1:3.0.9-1 | audit | 1:3.0.9-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/audit/1%3A3.0.9-1/` |
| libaudit1 | 1:3.0.9-1 | audit | 1:3.0.9-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/audit/1%3A3.0.9-1/` |
| libblkid1 | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| libbz2-1.0 | 1.0.8-5+b1 | bzip2 | 1.0.8-5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/bzip2/1.0.8-5/` |
| libc-bin | 2.36-9+deb12u13 | glibc | 2.36-9+deb12u13 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/glibc/2.36-9+deb12u13/` |
| libc6 | 2.36-9+deb12u13 | glibc | 2.36-9+deb12u13 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/glibc/2.36-9+deb12u13/` |
| libcap-ng0 | 0.8.3-1+b3 | libcap-ng | 0.8.3-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libcap-ng/0.8.3-1/` |
| libcap2 | 1:2.66-4+deb12u2+b2 | libcap2 | 1:2.66-4+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libcap2/1%3A2.66-4+deb12u2/` |
| libcom-err2 | 1.47.0-2+b2 | e2fsprogs | 1.47.0-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/e2fsprogs/1.47.0-2/` |
| libcrypt1 | 1:4.4.33-2 | libxcrypt | 1:4.4.33-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libxcrypt/1%3A4.4.33-2/` |
| libcurl3-gnutls | 7.88.1-10+deb12u15 | curl | 7.88.1-10+deb12u15 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/curl/7.88.1-10+deb12u15/` |
| libcurl4 | 7.88.1-10+deb12u15 | curl | 7.88.1-10+deb12u15 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/curl/7.88.1-10+deb12u15/` |
| libdb5.3 | 5.3.28+dfsg2-1 | db5.3 | 5.3.28+dfsg2-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/db5.3/5.3.28+dfsg2-1/` |
| libdebconfclient0 | 0.270 | cdebconf | 0.270 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/cdebconf/0.270/` |
| liberror-perl | 0.17029-2 | liberror-perl | 0.17029-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/liberror-perl/0.17029-2/` |
| libevent-core-2.1-7 | 2.1.12-stable-8+deb12u1 | libevent | 2.1.12-stable-8+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libevent/2.1.12-stable-8+deb12u1/` |
| libext2fs2 | 1.47.0-2+b2 | e2fsprogs | 1.47.0-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/e2fsprogs/1.47.0-2/` |
| libffi8 | 3.4.4-1 | libffi | 3.4.4-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libffi/3.4.4-1/` |
| libgcc-s1 | 12.2.0-14+deb12u1 | gcc-12 | 12.2.0-14+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gcc-12/12.2.0-14+deb12u1/` |
| libgcrypt20 | 1.10.1-3 | libgcrypt20 | 1.10.1-3 | Merged filesystem | [debian (libgcrypt20)](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-libgcrypt20-1.10.1-3.tar.gz) `debian/libgcrypt20/1.10.1-3/` |
| libgdbm-compat4 | 1.23-3 | gdbm | 1.23-3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gdbm/1.23-3/` |
| libgdbm6 | 1.23-3 | gdbm | 1.23-3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gdbm/1.23-3/` |
| libgmp10 | 2:6.2.1+dfsg1-1.1 | gmp | 2:6.2.1+dfsg1-1.1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gmp/2%3A6.2.1+dfsg1-1.1/` |
| libgnutls30 | 3.7.9-2+deb12u6 | gnutls28 | 3.7.9-2+deb12u6 | Merged filesystem | [debian (GnuTLS)](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-gnutls28-3.7.9-2-deb12u6.tar.gz) `debian/gnutls28/3.7.9-2+deb12u6/` |
| libgpg-error0 | 1.46-1 | libgpg-error | 1.46-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libgpg-error/1.46-1/` |
| libgpm2 | 1.20.7-10+b1 | gpm | 1.20.7-10 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gpm/1.20.7-10/` |
| libgssapi-krb5-2 | 1.20.1-2+deb12u5 | krb5 | 1.20.1-2+deb12u5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/krb5/1.20.1-2+deb12u5/` |
| libhogweed6 | 3.8.1-2 | nettle | 3.8.1-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/nettle/3.8.1-2/` |
| libidn2-0 | 2.3.3-1+b1 | libidn2 | 2.3.3-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libidn2/2.3.3-1/` |
| libk5crypto3 | 1.20.1-2+deb12u5 | krb5 | 1.20.1-2+deb12u5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/krb5/1.20.1-2+deb12u5/` |
| libkeyutils1 | 1.6.3-2 | keyutils | 1.6.3-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/keyutils/1.6.3-2/` |
| libkrb5-3 | 1.20.1-2+deb12u5 | krb5 | 1.20.1-2+deb12u5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/krb5/1.20.1-2+deb12u5/` |
| libkrb5support0 | 1.20.1-2+deb12u5 | krb5 | 1.20.1-2+deb12u5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/krb5/1.20.1-2+deb12u5/` |
| libldap-2.5-0 | 2.5.13+dfsg-5 | openldap | 2.5.13+dfsg-5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/openldap/2.5.13+dfsg-5/` |
| liblz4-1 | 1.9.4-1 | lz4 | 1.9.4-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/lz4/1.9.4-1/` |
| liblzma5 | 5.4.1-1 | xz-utils | 5.4.1-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/xz-utils/5.4.1-1/` |
| libmount1 | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| libnettle8 | 3.8.1-2 | nettle | 3.8.1-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/nettle/3.8.1-2/` |
| libnghttp2-14 | 1.52.0-1+deb12u3 | nghttp2 | 1.52.0-1+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/nghttp2/1.52.0-1+deb12u3/` |
| libp11-kit0 | 0.24.1-2 | p11-kit | 0.24.1-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/p11-kit/0.24.1-2/` |
| libpam-modules | 1.5.2-6+deb12u2 | pam | 1.5.2-6+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/pam/1.5.2-6+deb12u2/` |
| libpam-modules-bin | 1.5.2-6+deb12u2 | pam | 1.5.2-6+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/pam/1.5.2-6+deb12u2/` |
| libpam-runtime | 1.5.2-6+deb12u2 | pam | 1.5.2-6+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/pam/1.5.2-6+deb12u2/` |
| libpam0g | 1.5.2-6+deb12u2 | pam | 1.5.2-6+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/pam/1.5.2-6+deb12u2/` |
| libperl5.36 | 5.36.0-7+deb12u4 | perl | 5.36.0-7+deb12u4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/perl/5.36.0-7+deb12u4/` |
| libproc2-0 | 2:4.0.2-3 | procps | 2:4.0.2-3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/procps/2%3A4.0.2-3/` |
| libpsl5 | 0.21.2-1 | publicsuffix (the Public Suffix List compiled into libpsl5) | 20230209.2326-1 | Merged filesystem | [debian (publicsuffix)](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-publicsuffix-20230209.2326-1.tar.gz) `debian/publicsuffix/20230209.2326-1/` |
| librtmp1 | 2.4+20151223.gitfa8646d.1-2+b2 | rtmpdump | 2.4+20151223.gitfa8646d.1-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/rtmpdump/2.4+20151223.gitfa8646d.1-2/` |
| libsasl2-2 | 2.1.28+dfsg-10+deb12u1 | cyrus-sasl2 | 2.1.28+dfsg-10+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/cyrus-sasl2/2.1.28+dfsg-10+deb12u1/` |
| libsasl2-modules-db | 2.1.28+dfsg-10+deb12u1 | cyrus-sasl2 | 2.1.28+dfsg-10+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/cyrus-sasl2/2.1.28+dfsg-10+deb12u1/` |
| libseccomp2 | 2.5.4-1+deb12u1 | libseccomp | 2.5.4-1+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libseccomp/2.5.4-1+deb12u1/` |
| libselinux1 | 3.4-1+b6 | libselinux | 3.4-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libselinux/3.4-1/` |
| libsemanage-common | 3.4-1 | libsemanage | 3.4-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libsemanage/3.4-1/` |
| libsemanage2 | 3.4-1+b5 | libsemanage | 3.4-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libsemanage/3.4-1/` |
| libsepol2 | 3.4-2.1 | libsepol | 3.4-2.1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libsepol/3.4-2.1/` |
| libsmartcols1 | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| libsodium23 | 1.0.18-1+deb12u1 | libsodium | 1.0.18-1+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libsodium/1.0.18-1+deb12u1/` |
| libss2 | 1.47.0-2+b2 | e2fsprogs | 1.47.0-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/e2fsprogs/1.47.0-2/` |
| libssl3 | 3.0.22-1~deb12u2 | openssl | 3.0.22-1~deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/openssl/3.0.22-1~deb12u2/` |
| libstdc++6 | 12.2.0-14+deb12u1 | gcc-12 | 12.2.0-14+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gcc-12/12.2.0-14+deb12u1/` |
| libsystemd0 | 252.39-1~deb12u1 | systemd | 252.39-1~deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/systemd/252.39-1~deb12u1/` |
| libtasn1-6 | 4.19.0-2+deb12u1 | libtasn1-6 | 4.19.0-2+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libtasn1-6/4.19.0-2+deb12u1/` |
| libudev1 | 252.39-1~deb12u1 | systemd | 252.39-1~deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/systemd/252.39-1~deb12u1/` |
| libunistring2 | 1.0-2 | libunistring | 1.0-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libunistring/1.0-2/` |
| libutempter0 | 1.2.1-3 | libutempter | 1.2.1-3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libutempter/1.2.1-3/` |
| libuuid1 | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| libxxhash0 | 0.8.1-1 | xxhash | 0.8.1-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/xxhash/0.8.1-1/` |
| libzstd1 | 1.5.4+dfsg2-5 | libzstd | 1.5.4+dfsg2-5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libzstd/1.5.4+dfsg2-5/` |
| login | 1:4.13+dfsg1-1+deb12u2 | shadow | 1:4.13+dfsg1-1+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/shadow/1%3A4.13+dfsg1-1+deb12u2/` |
| logsave | 1.47.0-2+b2 | e2fsprogs | 1.47.0-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/e2fsprogs/1.47.0-2/` |
| mawk | 1.3.4.20200120-3.1 | mawk | 1.3.4.20200120-3.1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/mawk/1.3.4.20200120-3.1/` |
| mount | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| openssl | 3.0.22-1~deb12u2 | openssl | 3.0.22-1~deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/openssl/3.0.22-1~deb12u2/` |
| passwd | 1:4.13+dfsg1-1+deb12u2 | shadow | 1:4.13+dfsg1-1+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/shadow/1%3A4.13+dfsg1-1+deb12u2/` |
| perl | 5.36.0-7+deb12u4 | perl | 5.36.0-7+deb12u4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/perl/5.36.0-7+deb12u4/` |
| perl-base | 5.36.0-7+deb12u3 | perl | 5.36.0-7+deb12u3 | Lower layer | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/perl/5.36.0-7+deb12u3/` |
| perl-base | 5.36.0-7+deb12u4 | perl | 5.36.0-7+deb12u4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/perl/5.36.0-7+deb12u4/` |
| perl-modules-5.36 | 5.36.0-7+deb12u4 | perl | 5.36.0-7+deb12u4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/perl/5.36.0-7+deb12u4/` |
| procps | 2:4.0.2-3 | procps | 2:4.0.2-3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/procps/2%3A4.0.2-3/` |
| sed | 4.9-1 | sed | 4.9-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/sed/4.9-1/` |
| sysvinit-utils | 3.06-4 | sysvinit | 3.06-4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/sysvinit/3.06-4/` |
| tar | 1.34+dfsg-1.2+deb12u1 | tar | 1.34+dfsg-1.2+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/tar/1.34+dfsg-1.2+deb12u1/` |
| usr-is-merged | 37~deb12u1 | usrmerge | 37~deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/usrmerge/37~deb12u1/` |
| util-linux | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| util-linux-extra | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| vim | 2:9.0.1378-2+deb12u2 | vim | 2:9.0.1378-2+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/vim/2%3A9.0.1378-2+deb12u2/` |
| vim-common | 2:9.0.1378-2+deb12u2 | vim | 2:9.0.1378-2+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/vim/2%3A9.0.1378-2+deb12u2/` |
| vim-runtime | 2:9.0.1378-2+deb12u2 | vim | 2:9.0.1378-2+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/vim/2%3A9.0.1378-2+deb12u2/` |

## sandbox_prerequisites on linux/arm64

Manifest digest `sha256:26c413f810ded205af4c12b9a51fc9bfd332479645c881108772c8dc5176c915`
- v0.1.1 manifest digest `sha256:e70b542ebd1941a085d984df15788fbab3405b5810e1aeacb8a0a2ead73c9ac9`

| Binary package | Binary version | Source package | Exact source version | Layer | Asset and member directory |
|---|---|---|---|---|---|
| adduser | 3.134 | adduser | 3.134 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/adduser/3.134/` |
| apt | 2.6.1 | apt | 2.6.1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/apt/2.6.1/` |
| base-files | 12.4+deb12u13 | base-files | 12.4+deb12u13 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/base-files/12.4+deb12u13/` |
| base-passwd | 3.6.1 | base-passwd | 3.6.1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/base-passwd/3.6.1/` |
| bash | 5.2.15-2+b10 | bash | 5.2.15-2 | Lower layer | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/bash/5.2.15-2/` |
| bash | 5.2.15-2+b13 | bash | 5.2.15-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/bash/5.2.15-2/` |
| bsdutils | 1:2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| bubblewrap | 0.8.0-2+deb12u1 | bubblewrap | 0.8.0-2+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/bubblewrap/0.8.0-2+deb12u1/` |
| ca-certificates | 20250419~deb12u2 | ca-certificates | 20250419~deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/ca-certificates/20250419~deb12u2/` |
| coreutils | 9.1-1 | coreutils | 9.1-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/coreutils/9.1-1/` |
| curl | 7.88.1-10+deb12u15 | curl | 7.88.1-10+deb12u15 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/curl/7.88.1-10+deb12u15/` |
| dash | 0.5.12-2 | dash | 0.5.12-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/dash/0.5.12-2/` |
| debian-archive-keyring | 2023.3+deb12u2 | debian-archive-keyring | 2023.3+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/debian-archive-keyring/2023.3+deb12u2/` |
| debianutils | 5.7-0.5~deb12u1 | debianutils | 5.7-0.5~deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/debianutils/5.7-0.5~deb12u1/` |
| diffutils | 1:3.8-4 | diffutils | 1:3.8-4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/diffutils/1%3A3.8-4/` |
| dpkg | 1.21.22 | dpkg | 1.21.22 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/dpkg/1.21.22/` |
| e2fsprogs | 1.47.0-2+b2 | e2fsprogs | 1.47.0-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/e2fsprogs/1.47.0-2/` |
| findutils | 4.9.0-4 | findutils | 4.9.0-4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/findutils/4.9.0-4/` |
| gcc-12-base | 12.2.0-14+deb12u1 | gcc-12 | 12.2.0-14+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gcc-12/12.2.0-14+deb12u1/` |
| git | 1:2.39.5-0+deb12u3 | git | 1:2.39.5-0+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/git/1%3A2.39.5-0+deb12u3/` |
| git-man | 1:2.39.5-0+deb12u3 | git | 1:2.39.5-0+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/git/1%3A2.39.5-0+deb12u3/` |
| gpgv | 2.2.40-1.1+deb12u2 | gnupg2 | 2.2.40-1.1+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gnupg2/2.2.40-1.1+deb12u2/` |
| grep | 3.8-5 | grep | 3.8-5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/grep/3.8-5/` |
| gzip | 1.12-1 | gzip | 1.12-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gzip/1.12-1/` |
| hostname | 3.23+nmu1 | hostname | 3.23+nmu1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/hostname/3.23+nmu1/` |
| init-system-helpers | 1.65.2+deb12u1 | init-system-helpers | 1.65.2+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/init-system-helpers/1.65.2+deb12u1/` |
| less | 590-2.1~deb12u2 | less | 590-2.1~deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/less/590-2.1~deb12u2/` |
| libacl1 | 2.3.1-3 | acl | 2.3.1-3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/acl/2.3.1-3/` |
| libapt-pkg6.0 | 2.6.1 | apt | 2.6.1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/apt/2.6.1/` |
| libattr1 | 1:2.5.1-4 | attr | 1:2.5.1-4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/attr/1%3A2.5.1-4/` |
| libaudit-common | 1:3.0.9-1 | audit | 1:3.0.9-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/audit/1%3A3.0.9-1/` |
| libaudit1 | 1:3.0.9-1 | audit | 1:3.0.9-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/audit/1%3A3.0.9-1/` |
| libblkid1 | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| libbz2-1.0 | 1.0.8-5+b1 | bzip2 | 1.0.8-5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/bzip2/1.0.8-5/` |
| libc-bin | 2.36-9+deb12u13 | glibc | 2.36-9+deb12u13 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/glibc/2.36-9+deb12u13/` |
| libc6 | 2.36-9+deb12u13 | glibc | 2.36-9+deb12u13 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/glibc/2.36-9+deb12u13/` |
| libcap-ng0 | 0.8.3-1+b3 | libcap-ng | 0.8.3-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libcap-ng/0.8.3-1/` |
| libcap2 | 1:2.66-4+deb12u2+b2 | libcap2 | 1:2.66-4+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libcap2/1%3A2.66-4+deb12u2/` |
| libcom-err2 | 1.47.0-2+b2 | e2fsprogs | 1.47.0-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/e2fsprogs/1.47.0-2/` |
| libcrypt1 | 1:4.4.33-2 | libxcrypt | 1:4.4.33-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libxcrypt/1%3A4.4.33-2/` |
| libcurl3-gnutls | 7.88.1-10+deb12u15 | curl | 7.88.1-10+deb12u15 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/curl/7.88.1-10+deb12u15/` |
| libcurl4 | 7.88.1-10+deb12u15 | curl | 7.88.1-10+deb12u15 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/curl/7.88.1-10+deb12u15/` |
| libdb5.3 | 5.3.28+dfsg2-1 | db5.3 | 5.3.28+dfsg2-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/db5.3/5.3.28+dfsg2-1/` |
| libdebconfclient0 | 0.270 | cdebconf | 0.270 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/cdebconf/0.270/` |
| liberror-perl | 0.17029-2 | liberror-perl | 0.17029-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/liberror-perl/0.17029-2/` |
| libevent-core-2.1-7 | 2.1.12-stable-8+deb12u1 | libevent | 2.1.12-stable-8+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libevent/2.1.12-stable-8+deb12u1/` |
| libext2fs2 | 1.47.0-2+b2 | e2fsprogs | 1.47.0-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/e2fsprogs/1.47.0-2/` |
| libffi8 | 3.4.4-1 | libffi | 3.4.4-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libffi/3.4.4-1/` |
| libgcc-s1 | 12.2.0-14+deb12u1 | gcc-12 | 12.2.0-14+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gcc-12/12.2.0-14+deb12u1/` |
| libgcrypt20 | 1.10.1-3 | libgcrypt20 | 1.10.1-3 | Merged filesystem | [debian (libgcrypt20)](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-libgcrypt20-1.10.1-3.tar.gz) `debian/libgcrypt20/1.10.1-3/` |
| libgdbm-compat4 | 1.23-3 | gdbm | 1.23-3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gdbm/1.23-3/` |
| libgdbm6 | 1.23-3 | gdbm | 1.23-3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gdbm/1.23-3/` |
| libgmp10 | 2:6.2.1+dfsg1-1.1 | gmp | 2:6.2.1+dfsg1-1.1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gmp/2%3A6.2.1+dfsg1-1.1/` |
| libgnutls30 | 3.7.9-2+deb12u6 | gnutls28 | 3.7.9-2+deb12u6 | Merged filesystem | [debian (GnuTLS)](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-gnutls28-3.7.9-2-deb12u6.tar.gz) `debian/gnutls28/3.7.9-2+deb12u6/` |
| libgpg-error0 | 1.46-1 | libgpg-error | 1.46-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libgpg-error/1.46-1/` |
| libgpm2 | 1.20.7-10+b1 | gpm | 1.20.7-10 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gpm/1.20.7-10/` |
| libgssapi-krb5-2 | 1.20.1-2+deb12u5 | krb5 | 1.20.1-2+deb12u5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/krb5/1.20.1-2+deb12u5/` |
| libhogweed6 | 3.8.1-2 | nettle | 3.8.1-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/nettle/3.8.1-2/` |
| libidn2-0 | 2.3.3-1+b1 | libidn2 | 2.3.3-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libidn2/2.3.3-1/` |
| libk5crypto3 | 1.20.1-2+deb12u5 | krb5 | 1.20.1-2+deb12u5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/krb5/1.20.1-2+deb12u5/` |
| libkeyutils1 | 1.6.3-2 | keyutils | 1.6.3-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/keyutils/1.6.3-2/` |
| libkrb5-3 | 1.20.1-2+deb12u5 | krb5 | 1.20.1-2+deb12u5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/krb5/1.20.1-2+deb12u5/` |
| libkrb5support0 | 1.20.1-2+deb12u5 | krb5 | 1.20.1-2+deb12u5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/krb5/1.20.1-2+deb12u5/` |
| libldap-2.5-0 | 2.5.13+dfsg-5 | openldap | 2.5.13+dfsg-5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/openldap/2.5.13+dfsg-5/` |
| liblz4-1 | 1.9.4-1 | lz4 | 1.9.4-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/lz4/1.9.4-1/` |
| liblzma5 | 5.4.1-1 | xz-utils | 5.4.1-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/xz-utils/5.4.1-1/` |
| libmount1 | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| libnettle8 | 3.8.1-2 | nettle | 3.8.1-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/nettle/3.8.1-2/` |
| libnghttp2-14 | 1.52.0-1+deb12u3 | nghttp2 | 1.52.0-1+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/nghttp2/1.52.0-1+deb12u3/` |
| libp11-kit0 | 0.24.1-2 | p11-kit | 0.24.1-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/p11-kit/0.24.1-2/` |
| libpam-modules | 1.5.2-6+deb12u2 | pam | 1.5.2-6+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/pam/1.5.2-6+deb12u2/` |
| libpam-modules-bin | 1.5.2-6+deb12u2 | pam | 1.5.2-6+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/pam/1.5.2-6+deb12u2/` |
| libpam-runtime | 1.5.2-6+deb12u2 | pam | 1.5.2-6+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/pam/1.5.2-6+deb12u2/` |
| libpam0g | 1.5.2-6+deb12u2 | pam | 1.5.2-6+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/pam/1.5.2-6+deb12u2/` |
| libperl5.36 | 5.36.0-7+deb12u4 | perl | 5.36.0-7+deb12u4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/perl/5.36.0-7+deb12u4/` |
| libproc2-0 | 2:4.0.2-3 | procps | 2:4.0.2-3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/procps/2%3A4.0.2-3/` |
| libpsl5 | 0.21.2-1 | publicsuffix (the Public Suffix List compiled into libpsl5) | 20230209.2326-1 | Merged filesystem | [debian (publicsuffix)](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-publicsuffix-20230209.2326-1.tar.gz) `debian/publicsuffix/20230209.2326-1/` |
| librtmp1 | 2.4+20151223.gitfa8646d.1-2+b2 | rtmpdump | 2.4+20151223.gitfa8646d.1-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/rtmpdump/2.4+20151223.gitfa8646d.1-2/` |
| libsasl2-2 | 2.1.28+dfsg-10+deb12u1 | cyrus-sasl2 | 2.1.28+dfsg-10+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/cyrus-sasl2/2.1.28+dfsg-10+deb12u1/` |
| libsasl2-modules-db | 2.1.28+dfsg-10+deb12u1 | cyrus-sasl2 | 2.1.28+dfsg-10+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/cyrus-sasl2/2.1.28+dfsg-10+deb12u1/` |
| libseccomp2 | 2.5.4-1+deb12u1 | libseccomp | 2.5.4-1+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libseccomp/2.5.4-1+deb12u1/` |
| libselinux1 | 3.4-1+b6 | libselinux | 3.4-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libselinux/3.4-1/` |
| libsemanage-common | 3.4-1 | libsemanage | 3.4-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libsemanage/3.4-1/` |
| libsemanage2 | 3.4-1+b5 | libsemanage | 3.4-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libsemanage/3.4-1/` |
| libsepol2 | 3.4-2.1 | libsepol | 3.4-2.1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libsepol/3.4-2.1/` |
| libsmartcols1 | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| libsodium23 | 1.0.18-1+deb12u1 | libsodium | 1.0.18-1+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libsodium/1.0.18-1+deb12u1/` |
| libss2 | 1.47.0-2+b2 | e2fsprogs | 1.47.0-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/e2fsprogs/1.47.0-2/` |
| libssl3 | 3.0.22-1~deb12u2 | openssl | 3.0.22-1~deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/openssl/3.0.22-1~deb12u2/` |
| libstdc++6 | 12.2.0-14+deb12u1 | gcc-12 | 12.2.0-14+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/gcc-12/12.2.0-14+deb12u1/` |
| libsystemd0 | 252.39-1~deb12u1 | systemd | 252.39-1~deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/systemd/252.39-1~deb12u1/` |
| libtasn1-6 | 4.19.0-2+deb12u1 | libtasn1-6 | 4.19.0-2+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libtasn1-6/4.19.0-2+deb12u1/` |
| libudev1 | 252.39-1~deb12u1 | systemd | 252.39-1~deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/systemd/252.39-1~deb12u1/` |
| libunistring2 | 1.0-2 | libunistring | 1.0-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libunistring/1.0-2/` |
| libutempter0 | 1.2.1-3 | libutempter | 1.2.1-3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libutempter/1.2.1-3/` |
| libuuid1 | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| libxxhash0 | 0.8.1-1 | xxhash | 0.8.1-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/xxhash/0.8.1-1/` |
| libzstd1 | 1.5.4+dfsg2-5 | libzstd | 1.5.4+dfsg2-5 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/libzstd/1.5.4+dfsg2-5/` |
| login | 1:4.13+dfsg1-1+deb12u2 | shadow | 1:4.13+dfsg1-1+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/shadow/1%3A4.13+dfsg1-1+deb12u2/` |
| logsave | 1.47.0-2+b2 | e2fsprogs | 1.47.0-2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/e2fsprogs/1.47.0-2/` |
| mawk | 1.3.4.20200120-3.1 | mawk | 1.3.4.20200120-3.1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/mawk/1.3.4.20200120-3.1/` |
| mount | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| openssl | 3.0.22-1~deb12u2 | openssl | 3.0.22-1~deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/openssl/3.0.22-1~deb12u2/` |
| passwd | 1:4.13+dfsg1-1+deb12u2 | shadow | 1:4.13+dfsg1-1+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/shadow/1%3A4.13+dfsg1-1+deb12u2/` |
| perl | 5.36.0-7+deb12u4 | perl | 5.36.0-7+deb12u4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/perl/5.36.0-7+deb12u4/` |
| perl-base | 5.36.0-7+deb12u3 | perl | 5.36.0-7+deb12u3 | Lower layer | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/perl/5.36.0-7+deb12u3/` |
| perl-base | 5.36.0-7+deb12u4 | perl | 5.36.0-7+deb12u4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/perl/5.36.0-7+deb12u4/` |
| perl-modules-5.36 | 5.36.0-7+deb12u4 | perl | 5.36.0-7+deb12u4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/perl/5.36.0-7+deb12u4/` |
| procps | 2:4.0.2-3 | procps | 2:4.0.2-3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/procps/2%3A4.0.2-3/` |
| sed | 4.9-1 | sed | 4.9-1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/sed/4.9-1/` |
| sysvinit-utils | 3.06-4 | sysvinit | 3.06-4 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/sysvinit/3.06-4/` |
| tar | 1.34+dfsg-1.2+deb12u1 | tar | 1.34+dfsg-1.2+deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/tar/1.34+dfsg-1.2+deb12u1/` |
| usr-is-merged | 37~deb12u1 | usrmerge | 37~deb12u1 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/usrmerge/37~deb12u1/` |
| util-linux | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| util-linux-extra | 2.38.1-5+deb12u3 | util-linux | 2.38.1-5+deb12u3 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/util-linux/2.38.1-5+deb12u3/` |
| vim | 2:9.0.1378-2+deb12u2 | vim | 2:9.0.1378-2+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/vim/2%3A9.0.1378-2+deb12u2/` |
| vim-common | 2:9.0.1378-2+deb12u2 | vim | 2:9.0.1378-2+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/vim/2%3A9.0.1378-2+deb12u2/` |
| vim-runtime | 2:9.0.1378-2+deb12u2 | vim | 2:9.0.1378-2+deb12u2 | Merged filesystem | [debian](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-debian.tar.gz) `debian/vim/2%3A9.0.1378-2+deb12u2/` |

## tool_worker on linux/arm64

Manifest digest `sha256:47a6b3007e4c5a44b7a45ccd318d0020f827340865e8ae9309ce4efdd9e5a5b9`
- v0.1.1 manifest digest `sha256:7a0f223754b81c6408ed5040a34619fa8af5a4f895191a9dd615bb04568866ad`

| Binary package | Binary version | Source package | Exact source version | Layer | Asset and member directory |
|---|---|---|---|---|---|
| ada-libs | 4.0.0-r0 | ada | 4.0.0-r0 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/ada/4.0.0-r0/` |
| alpine-baselayout | 3.7.2-r1 | alpine-baselayout | 3.7.2-r1 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/alpine-baselayout/3.7.2-r1/` |
| alpine-baselayout-data | 3.7.2-r1 | alpine-baselayout | 3.7.2-r1 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/alpine-baselayout/3.7.2-r1/` |
| apk-tools | 3.0.8-r0 | apk-tools | 3.0.8-r0 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/apk-tools/3.0.8-r0/` |
| bash | 5.3.9-r1 | bash | 5.3.9-r1 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/bash/5.3.9-r1/` |
| busybox | 1.37.0-r31 | busybox | 1.37.0-r31 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/busybox/1.37.0-r31/` |
| busybox-binsh | 1.37.0-r31 | busybox | 1.37.0-r31 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/busybox/1.37.0-r31/` |
| ca-certificates | 20260909-r0 | ca-certificates | 20260909-r0 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/ca-certificates/20260909-r0/` |
| ca-certificates-bundle | 20260909-r0 | ca-certificates | 20260909-r0 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/ca-certificates/20260909-r0/` |
| git | 2.54.0-r0 | git | 2.54.0-r0 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/git/2.54.0-r0/` |
| git-init-template | 2.54.0-r0 | git | 2.54.0-r0 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/git/2.54.0-r0/` |
| libapk | 3.0.8-r0 | apk-tools | 3.0.8-r0 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/apk-tools/3.0.8-r0/` |
| libgcc | 15.2.0-r5 | gcc | 15.2.0-r5 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/gcc/15.2.0-r5/` |
| libidn2 | 2.3.8-r0 | libidn2 | 2.3.8-r0 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/libidn2/2.3.8-r0/` |
| libstdc++ | 15.2.0-r5 | gcc | 15.2.0-r5 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/gcc/15.2.0-r5/` |
| libunistring | 1.4.2-r0 | libunistring | 1.4.2-r0 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/libunistring/1.4.2-r0/` |
| musl-utils | 1.2.6-r2 | musl | 1.2.6-r2 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/musl/1.2.6-r2/` |
| readline | 8.3.3-r1 | readline | 8.3.3-r1 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/readline/8.3.3-r1/` |
| scanelf | 1.3.9-r1 | pax-utils | 1.3.9-r1 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/pax-utils/1.3.9-r1/` |
| ssl_client | 1.37.0-r31 | busybox | 1.37.0-r31 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/busybox/1.37.0-r31/` |
| zstd-libs | 1.5.7-r2 | zstd | 1.5.7-r2 | Merged filesystem | [alpine](https://github.com/koltsovdev/pandbox-sources/releases/download/v0.1.0/pandbox-sources-v0.1.0-alpine.tar.gz) `alpine/zstd/1.5.7-r2/` |


## Replacing shared libraries

Use the image manifest digest and architecture in this index to locate the exact source version and distribution build recipe. Rebuild the library for the same architecture and libc family. Preserve its shared-object name (SONAME) and its ABI. The file manifest includes the Debian packaging inputs and the Alpine APKBUILD, packaging files, patch files and distfiles.

A local derivative image can use your replacement. In the Dockerfile below, set `IMAGE` to the exact role and architecture manifest. Build with the matching platform, and use the installed library path and SONAME for that image.

```dockerfile
ARG IMAGE
FROM ${IMAGE}
COPY library/ /usr/local/lib/pandbox-user/
ENV LD_LIBRARY_PATH=/usr/local/lib/pandbox-user
```

Place the replacement shared object in `library/` under the original SONAME, or add a symlink under that name. Run the affected executable in the derivative and confirm the loaded path with the image's ELF interpreter and its `--list` option. For components loaded by absolute path or as plugins, replace the exact file in the derivative. If you modify the C library itself, rebuild and replace its loader and runtime files as a matching set. A user build from the published product source can assemble the resulting derivative using its own image references.

The checks for v0.1.0 inspected ELF interpreters, SONAMEs and dynamic dependencies on both architectures. On ARM64, the extracted Debian loader selected an alternate copy of `libidn2.so.0` for the shipped curl, and the extracted Alpine loader selected an alternate copy of `libstdc++.so.6` for the shipped Node.js. Both executables ran with the alternate path. Each probe used an unchanged ABI-compatible library copied to that directory. For combinations covered by the GCC Runtime Library Exception, the applicable exception text accompanies the GCC source and is recorded in the notice. Where a distribution ships the executable or library under a copyleft license, the exact corresponding source and packaging inputs are indexed above.
