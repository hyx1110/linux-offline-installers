# Zabbix 5.0.47 及依赖的一次性离线下载清单

适用于截图中的 **RHEL 7.9 x86_64** 内网隔离试用。清单包含 **219 个 RPM、5 个签名公钥**。RPM 合计约 138 MiB。每个 RPM 已实际下载，并与来源仓库的 SHA-256 核对。基础系统库覆盖依赖闭包，目标机已装且符合依赖的包由 Yum 复用。

本次组合为 **Zabbix 5.0.47、Nginx 1.16、PHP 7.2、MariaDB 10.5**。Web 端采用 Zabbix 为 EL7 提供的 Nginx/SCL 配置，使这份离线依赖可以从公开仓库收齐。RHEL 7.9 发行版标识和 RPM 自身能力来自现有系统。未在目标 RHEL 虚拟机实际安装。Zabbix 5.0 已结束官方支持，CentOS Vault 包为冻结归档，按隔离试用组合准备。 [EL7 前端安装方式](https://www.zabbix.com/documentation/5.0/en/manual/installation/frontend/frontend_on_rhel7) · [Zabbix 5.0 支持周期](https://assets.zabbix.com/files/MSP_TSTC.pdf#page=4) · [Red Hat 对外部软件包的支持边界](https://access.redhat.com/kb/5632441)

## 下载、转入内网与预检

从外网一次下载配套的 ZIP，或使用下方直链按文件下载。ZIP 内已有 RPM、本地 Yum 仓库索引、签名公钥、SHA-256 校验表和便于批量下载的 `URLS.txt`。

将解压后的整个 `Zabbix-5.0.47-EL7-x86_64-offline` 目录转入服务器。路径使用不含空格的目录名。在该目录验证文件完整性。

```sh
sha256sum -c SHA256SUMS
```

后续预检只指明 Zabbix、数据库和管理工具，让 Yum 从本地仓库选择实际缺少的包。使用 `--assumeno` 查看拟安装依赖及对已装软件的影响。数据库文件计划落在 `/data/zabbix/mysql`。

```sh
(
  set -e
  bundle=$(pwd -P)
  repo_cfg=$(mktemp -d)
  trap 'rm -rf -- "$repo_cfg"' EXIT
  cat > "$repo_cfg/zabbix-offline.repo" <<EOF
[zabbix-offline]
name=Zabbix EL7 offline
baseurl=file://$bundle
enabled=1
gpgcheck=1
gpgkey=file://$bundle/keys/RPM-GPG-KEY-ZABBIX-A14FE591 file://$bundle/keys/RPM-GPG-KEY-ZABBIX-79EA5ED4 file://$bundle/keys/RPM-GPG-KEY-CentOS-7 file://$bundle/keys/RPM-GPG-KEY-CentOS-SIG-SCLo file://$bundle/keys/RPM-GPG-KEY-redhat-release2
EOF
  sudo yum --setopt="reposdir=$repo_cfg" --disablerepo="*" \
    --enablerepo=zabbix-offline --assumeno install \
    zabbix-server-mysql zabbix-web-mysql-scl zabbix-nginx-conf-scl \
    zabbix-agent zabbix-sender rh-mariadb105-mariadb-server policycoreutils-python
)
```

将预检的事务摘要发回，尤其是 `Updating`、`Downgrading`、`Removing` 或版本冲突。若目标机上的 Red Hat 软件包版本与公开归档版本不一致，以事务结果确定哪些包应由单位 RHEL 镜像补齐。

## 官方签名公钥

| 文件 | 指纹 |
| --- | --- |
| [RPM-GPG-KEY-ZABBIX-A14FE591](https://repo.zabbix.com/RPM-GPG-KEY-ZABBIX-A14FE591) | `A1848F5352D022B9471D83D0082AB56BA14FE591` |
| [RPM-GPG-KEY-ZABBIX-79EA5ED4](https://repo.zabbix.com/RPM-GPG-KEY-ZABBIX-79EA5ED4) | `FBABD5FB20255ECAB22EE194D13D58E479EA5ED4` |
| [RPM-GPG-KEY-CentOS-7](https://www.centos.org/keys/RPM-GPG-KEY-CentOS-7) | `6341AB2753D78A78A7C27BB124C6A8A7F4A80EB5` |
| [RPM-GPG-KEY-CentOS-SIG-SCLo](https://www.centos.org/keys/RPM-GPG-KEY-CentOS-SIG-SCLo) | `C4DBD535B1FBBA14F8BA64A84EB84E71F2EE9D55` |
| [RPM-GPG-KEY-redhat-release2](https://security.access.redhat.com/data/fd431d51.txt) | `567E347AD0044ADE55BA8A5F199E2F91FD431D51` |

## Zabbix 本体与 fping（8 个）

| RPM 直链 | 来源 |
| --- | --- |
| [fping-5.1-1.el7.x86_64.rpm](https://repo.zabbix.com/non-supported/rhel/7/x86_64/fping-5.1-1.el7.x86_64.rpm) | Zabbix 官方附加仓库 |
| [zabbix-agent-5.0.47-1.el7.x86_64.rpm](https://repo.zabbix.com/zabbix/5.0/rhel/7/x86_64/zabbix-agent-5.0.47-1.el7.x86_64.rpm) | Zabbix 官方 |
| [zabbix-nginx-conf-scl-5.0.47-1.el7.noarch.rpm](https://repo.zabbix.com/zabbix/5.0/rhel/7/x86_64/frontend/zabbix-nginx-conf-scl-5.0.47-1.el7.noarch.rpm) | Zabbix 官方 |
| [zabbix-sender-5.0.47-1.el7.x86_64.rpm](https://repo.zabbix.com/zabbix/5.0/rhel/7/x86_64/zabbix-sender-5.0.47-1.el7.x86_64.rpm) | Zabbix 官方 |
| [zabbix-server-mysql-5.0.47-1.el7.x86_64.rpm](https://repo.zabbix.com/zabbix/5.0/rhel/7/x86_64/zabbix-server-mysql-5.0.47-1.el7.x86_64.rpm) | Zabbix 官方 |
| [zabbix-web-5.0.47-1.el7.noarch.rpm](https://repo.zabbix.com/zabbix/5.0/rhel/7/x86_64/frontend/zabbix-web-5.0.47-1.el7.noarch.rpm) | Zabbix 官方 |
| [zabbix-web-deps-scl-5.0.47-1.el7.noarch.rpm](https://repo.zabbix.com/zabbix/5.0/rhel/7/x86_64/frontend/zabbix-web-deps-scl-5.0.47-1.el7.noarch.rpm) | Zabbix 官方 |
| [zabbix-web-mysql-scl-5.0.47-1.el7.noarch.rpm](https://repo.zabbix.com/zabbix/5.0/rhel/7/x86_64/frontend/zabbix-web-mysql-scl-5.0.47-1.el7.noarch.rpm) | Zabbix 官方 |

## PHP、Nginx 与 MariaDB 的 Software Collections 软件集合（25 个）

| RPM 直链 | 来源 |
| --- | --- |
| [rh-mariadb105-mariadb-10.5.16-2.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/sclo/x86_64/rh/Packages/r/rh-mariadb105-mariadb-10.5.16-2.el7.x86_64.rpm) | CentOS Vault 7.9 SCLo RH |
| [rh-mariadb105-mariadb-common-10.5.16-2.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/sclo/x86_64/rh/Packages/r/rh-mariadb105-mariadb-common-10.5.16-2.el7.x86_64.rpm) | CentOS Vault 7.9 SCLo RH |
| [rh-mariadb105-mariadb-config-10.5.16-2.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/sclo/x86_64/rh/Packages/r/rh-mariadb105-mariadb-config-10.5.16-2.el7.x86_64.rpm) | CentOS Vault 7.9 SCLo RH |
| [rh-mariadb105-mariadb-errmsg-10.5.16-2.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/sclo/x86_64/rh/Packages/r/rh-mariadb105-mariadb-errmsg-10.5.16-2.el7.x86_64.rpm) | CentOS Vault 7.9 SCLo RH |
| [rh-mariadb105-mariadb-libs-10.5.16-2.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/sclo/x86_64/rh/Packages/r/rh-mariadb105-mariadb-libs-10.5.16-2.el7.x86_64.rpm) | CentOS Vault 7.9 SCLo RH |
| [rh-mariadb105-mariadb-server-10.5.16-2.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/sclo/x86_64/rh/Packages/r/rh-mariadb105-mariadb-server-10.5.16-2.el7.x86_64.rpm) | CentOS Vault 7.9 SCLo RH |
| [rh-mariadb105-runtime-3.7-1.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/sclo/x86_64/rh/Packages/r/rh-mariadb105-runtime-3.7-1.el7.x86_64.rpm) | CentOS Vault 7.9 SCLo RH |
| [rh-nginx116-nginx-1.16.1-6.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/sclo/x86_64/rh/Packages/r/rh-nginx116-nginx-1.16.1-6.el7.x86_64.rpm) | CentOS Vault 7.9 SCLo RH |
| [rh-nginx116-runtime-1.16-1.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/sclo/x86_64/rh/Packages/r/rh-nginx116-runtime-1.16-1.el7.x86_64.rpm) | CentOS Vault 7.9 SCLo RH |
| [rh-php72-1-2.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/sclo/x86_64/rh/Packages/r/rh-php72-1-2.el7.x86_64.rpm) | CentOS Vault 7.9 SCLo RH |
| [rh-php72-php-bcmath-7.2.24-1.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/sclo/x86_64/rh/Packages/r/rh-php72-php-bcmath-7.2.24-1.el7.x86_64.rpm) | CentOS Vault 7.9 SCLo RH |
| [rh-php72-php-cli-7.2.24-1.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/sclo/x86_64/rh/Packages/r/rh-php72-php-cli-7.2.24-1.el7.x86_64.rpm) | CentOS Vault 7.9 SCLo RH |
| [rh-php72-php-common-7.2.24-1.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/sclo/x86_64/rh/Packages/r/rh-php72-php-common-7.2.24-1.el7.x86_64.rpm) | CentOS Vault 7.9 SCLo RH |
| [rh-php72-php-fpm-7.2.24-1.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/sclo/x86_64/rh/Packages/r/rh-php72-php-fpm-7.2.24-1.el7.x86_64.rpm) | CentOS Vault 7.9 SCLo RH |
| [rh-php72-php-gd-7.2.24-1.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/sclo/x86_64/rh/Packages/r/rh-php72-php-gd-7.2.24-1.el7.x86_64.rpm) | CentOS Vault 7.9 SCLo RH |
| [rh-php72-php-json-7.2.24-1.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/sclo/x86_64/rh/Packages/r/rh-php72-php-json-7.2.24-1.el7.x86_64.rpm) | CentOS Vault 7.9 SCLo RH |
| [rh-php72-php-ldap-7.2.24-1.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/sclo/x86_64/rh/Packages/r/rh-php72-php-ldap-7.2.24-1.el7.x86_64.rpm) | CentOS Vault 7.9 SCLo RH |
| [rh-php72-php-mbstring-7.2.24-1.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/sclo/x86_64/rh/Packages/r/rh-php72-php-mbstring-7.2.24-1.el7.x86_64.rpm) | CentOS Vault 7.9 SCLo RH |
| [rh-php72-php-mysqlnd-7.2.24-1.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/sclo/x86_64/rh/Packages/r/rh-php72-php-mysqlnd-7.2.24-1.el7.x86_64.rpm) | CentOS Vault 7.9 SCLo RH |
| [rh-php72-php-pdo-7.2.24-1.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/sclo/x86_64/rh/Packages/r/rh-php72-php-pdo-7.2.24-1.el7.x86_64.rpm) | CentOS Vault 7.9 SCLo RH |
| [rh-php72-php-pear-1.10.5-1.el7.noarch.rpm](https://vault.centos.org/7.9.2009/sclo/x86_64/rh/Packages/r/rh-php72-php-pear-1.10.5-1.el7.noarch.rpm) | CentOS Vault 7.9 SCLo RH |
| [rh-php72-php-process-7.2.24-1.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/sclo/x86_64/rh/Packages/r/rh-php72-php-process-7.2.24-1.el7.x86_64.rpm) | CentOS Vault 7.9 SCLo RH |
| [rh-php72-php-xml-7.2.24-1.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/sclo/x86_64/rh/Packages/r/rh-php72-php-xml-7.2.24-1.el7.x86_64.rpm) | CentOS Vault 7.9 SCLo RH |
| [rh-php72-php-zip-7.2.24-1.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/sclo/x86_64/rh/Packages/r/rh-php72-php-zip-7.2.24-1.el7.x86_64.rpm) | CentOS Vault 7.9 SCLo RH |
| [rh-php72-runtime-1-2.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/sclo/x86_64/rh/Packages/r/rh-php72-runtime-1-2.el7.x86_64.rpm) | CentOS Vault 7.9 SCLo RH |

## Red Hat UBI 7 公共基础依赖（31 个）

| RPM 直链 | 来源 |
| --- | --- |
| [ca-certificates-2023.2.60_v7.0.306-72.el7_9.noarch.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/c/ca-certificates-2023.2.60_v7.0.306-72.el7_9.noarch.rpm) | Red Hat 公共 UBI 7 |
| [curl-7.29.0-59.el7_9.2.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/c/curl-7.29.0-59.el7_9.2.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [diffutils-3.3-6.el7_9.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/d/diffutils-3.3-6.el7_9.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [expat-2.1.0-15.el7_9.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/e/expat-2.1.0-15.el7_9.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [glibc-2.17-326.el7_9.3.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/g/glibc-2.17-326.el7_9.3.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [glibc-common-2.17-326.el7_9.3.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/g/glibc-common-2.17-326.el7_9.3.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [kpartx-0.4.9-136.el7_9.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/k/kpartx-0.4.9-136.el7_9.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [krb5-libs-1.15.1-55.el7_9.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/k/krb5-libs-1.15.1-55.el7_9.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [libcurl-7.29.0-59.el7_9.2.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/l/libcurl-7.29.0-59.el7_9.2.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [libssh2-1.8.0-4.el7_9.1.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/l/libssh2-1.8.0-4.el7_9.1.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [libwebp-0.3.0-11.el7.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/l/libwebp-0.3.0-11.el7.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [libX11-1.6.7-5.el7_9.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/l/libX11-1.6.7-5.el7_9.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [libX11-common-1.6.7-5.el7_9.noarch.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/l/libX11-common-1.6.7-5.el7_9.noarch.rpm) | Red Hat 公共 UBI 7 |
| [libXpm-3.5.12-2.el7_9.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/l/libXpm-3.5.12-2.el7_9.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [net-snmp-libs-5.7.2-49.el7_9.4.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/n/net-snmp-libs-5.7.2-49.el7_9.4.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [nspr-4.35.0-1.el7_9.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/n/nspr-4.35.0-1.el7_9.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [nss-3.90.0-2.el7_9.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/n/nss-3.90.0-2.el7_9.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [nss-pem-1.0.3-7.el7_9.1.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/n/nss-pem-1.0.3-7.el7_9.1.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [nss-softokn-3.90.0-6.el7_9.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/n/nss-softokn-3.90.0-6.el7_9.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [nss-softokn-freebl-3.90.0-6.el7_9.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/n/nss-softokn-freebl-3.90.0-6.el7_9.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [nss-sysinit-3.90.0-2.el7_9.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/n/nss-sysinit-3.90.0-2.el7_9.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [nss-tools-3.90.0-2.el7_9.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/n/nss-tools-3.90.0-2.el7_9.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [nss-util-3.90.0-1.el7_9.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/n/nss-util-3.90.0-1.el7_9.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [openssl-libs-1.0.2k-26.el7_9.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/o/openssl-libs-1.0.2k-26.el7_9.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [python-2.7.5-94.el7_9.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/p/python-2.7.5-94.el7_9.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [python-libs-2.7.5-94.el7_9.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/p/python-libs-2.7.5-94.el7_9.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [systemd-219-78.el7_9.9.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/s/systemd-219-78.el7_9.9.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [systemd-libs-219-78.el7_9.9.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/s/systemd-libs-219-78.el7_9.9.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [systemd-sysv-219-78.el7_9.9.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/s/systemd-sysv-219-78.el7_9.9.x86_64.rpm) | Red Hat 公共 UBI 7 |
| [tzdata-2024a-1.el7.noarch.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/t/tzdata-2024a-1.el7.noarch.rpm) | Red Hat 公共 UBI 7 |
| [zlib-1.2.7-21.el7_9.x86_64.rpm](https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi/server/7/7Server/x86_64/os/Packages/z/zlib-1.2.7-21.el7_9.x86_64.rpm) | Red Hat 公共 UBI 7 |

## CentOS 7.9 归档基础依赖和备用系统库（155 个）

| RPM 直链 | 来源 |
| --- | --- |
| [acl-2.2.51-15.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/acl-2.2.51-15.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [audit-libs-2.8.5-4.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/audit-libs-2.8.5-4.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [audit-libs-python-2.8.5-4.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/audit-libs-python-2.8.5-4.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [basesystem-10.0-7.el7.centos.noarch.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/basesystem-10.0-7.el7.centos.noarch.rpm) | CentOS Vault 7.9 Base |
| [bash-4.2.46-35.el7_9.x86_64.rpm](https://vault.centos.org/7.9.2009/updates/x86_64/Packages/bash-4.2.46-35.el7_9.x86_64.rpm) | CentOS Vault 7.9 Updates |
| [binutils-2.27-44.base.el7_9.1.x86_64.rpm](https://vault.centos.org/7.9.2009/updates/x86_64/Packages/binutils-2.27-44.base.el7_9.1.x86_64.rpm) | CentOS Vault 7.9 Updates |
| [bzip2-libs-1.0.6-13.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/bzip2-libs-1.0.6-13.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [checkpolicy-2.5-8.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/checkpolicy-2.5-8.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [chkconfig-1.7.6-1.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/chkconfig-1.7.6-1.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [coreutils-8.22-24.el7_9.2.x86_64.rpm](https://vault.centos.org/7.9.2009/updates/x86_64/Packages/coreutils-8.22-24.el7_9.2.x86_64.rpm) | CentOS Vault 7.9 Updates |
| [cpio-2.11-28.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/cpio-2.11-28.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [cracklib-2.9.0-11.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/cracklib-2.9.0-11.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [cracklib-dicts-2.9.0-11.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/cracklib-dicts-2.9.0-11.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [cryptsetup-libs-2.0.3-6.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/cryptsetup-libs-2.0.3-6.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [cyrus-sasl-lib-2.1.26-24.el7_9.x86_64.rpm](https://vault.centos.org/7.9.2009/updates/x86_64/Packages/cyrus-sasl-lib-2.1.26-24.el7_9.x86_64.rpm) | CentOS Vault 7.9 Updates |
| [dbus-1.10.24-15.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/dbus-1.10.24-15.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [dbus-libs-1.10.24-15.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/dbus-libs-1.10.24-15.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [dejavu-fonts-common-2.33-6.el7.noarch.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/dejavu-fonts-common-2.33-6.el7.noarch.rpm) | CentOS Vault 7.9 Base |
| [dejavu-sans-fonts-2.33-6.el7.noarch.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/dejavu-sans-fonts-2.33-6.el7.noarch.rpm) | CentOS Vault 7.9 Base |
| [device-mapper-1.02.170-6.el7_9.5.x86_64.rpm](https://vault.centos.org/7.9.2009/updates/x86_64/Packages/device-mapper-1.02.170-6.el7_9.5.x86_64.rpm) | CentOS Vault 7.9 Updates |
| [device-mapper-libs-1.02.170-6.el7_9.5.x86_64.rpm](https://vault.centos.org/7.9.2009/updates/x86_64/Packages/device-mapper-libs-1.02.170-6.el7_9.5.x86_64.rpm) | CentOS Vault 7.9 Updates |
| [dracut-033-572.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/dracut-033-572.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [elfutils-default-yama-scope-0.176-5.el7.noarch.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/elfutils-default-yama-scope-0.176-5.el7.noarch.rpm) | CentOS Vault 7.9 Base |
| [elfutils-libelf-0.176-5.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/elfutils-libelf-0.176-5.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [elfutils-libs-0.176-5.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/elfutils-libs-0.176-5.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [filesystem-3.2-25.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/filesystem-3.2-25.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [findutils-4.5.11-6.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/findutils-4.5.11-6.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [fontconfig-2.13.0-4.3.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/fontconfig-2.13.0-4.3.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [fontpackages-filesystem-1.44-8.el7.noarch.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/fontpackages-filesystem-1.44-8.el7.noarch.rpm) | CentOS Vault 7.9 Base |
| [freetype-2.8-14.el7_9.1.x86_64.rpm](https://vault.centos.org/7.9.2009/updates/x86_64/Packages/freetype-2.8-14.el7_9.1.x86_64.rpm) | CentOS Vault 7.9 Updates |
| [gawk-4.0.2-4.el7_3.1.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/gawk-4.0.2-4.el7_3.1.x86_64.rpm) | CentOS Vault 7.9 Base |
| [gd-2.0.35-27.el7_9.x86_64.rpm](https://vault.centos.org/7.9.2009/updates/x86_64/Packages/gd-2.0.35-27.el7_9.x86_64.rpm) | CentOS Vault 7.9 Updates |
| [gdbm-1.10-8.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/gdbm-1.10-8.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [glib2-2.56.1-9.el7_9.x86_64.rpm](https://vault.centos.org/7.9.2009/updates/x86_64/Packages/glib2-2.56.1-9.el7_9.x86_64.rpm) | CentOS Vault 7.9 Updates |
| [gmp-6.0.0-15.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/gmp-6.0.0-15.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [grep-2.20-3.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/grep-2.20-3.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [groff-base-1.22.2-8.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/groff-base-1.22.2-8.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [gzip-1.5-11.el7_9.x86_64.rpm](https://vault.centos.org/7.9.2009/updates/x86_64/Packages/gzip-1.5-11.el7_9.x86_64.rpm) | CentOS Vault 7.9 Updates |
| [hardlink-1.0-19.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/hardlink-1.0-19.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [info-5.1-5.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/info-5.1-5.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [iproute-4.11.0-30.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/iproute-4.11.0-30.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [iptables-1.4.21-35.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/iptables-1.4.21-35.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [json-c-0.11-4.el7_0.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/json-c-0.11-4.el7_0.x86_64.rpm) | CentOS Vault 7.9 Base |
| [keyutils-libs-1.5.8-3.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/keyutils-libs-1.5.8-3.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [kmod-20-28.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/kmod-20-28.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [kmod-libs-20-28.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/kmod-libs-20-28.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libacl-2.2.51-15.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libacl-2.2.51-15.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libaio-0.3.109-13.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libaio-0.3.109-13.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libattr-2.4.46-13.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libattr-2.4.46-13.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libblkid-2.23.2-65.el7_9.1.x86_64.rpm](https://vault.centos.org/7.9.2009/updates/x86_64/Packages/libblkid-2.23.2-65.el7_9.1.x86_64.rpm) | CentOS Vault 7.9 Updates |
| [libcap-2.22-11.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libcap-2.22-11.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libcap-ng-0.7.5-4.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libcap-ng-0.7.5-4.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libcgroup-0.41-21.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libcgroup-0.41-21.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libcom_err-1.42.9-19.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libcom_err-1.42.9-19.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libdb-5.3.21-25.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libdb-5.3.21-25.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libdb-utils-5.3.21-25.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libdb-utils-5.3.21-25.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libedit-3.0-12.20121213cvs.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libedit-3.0-12.20121213cvs.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libevent-2.0.21-4.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libevent-2.0.21-4.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libffi-3.0.13-19.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libffi-3.0.13-19.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libgcc-4.8.5-44.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libgcc-4.8.5-44.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libgcrypt-1.5.3-14.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libgcrypt-1.5.3-14.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libgpg-error-1.12-3.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libgpg-error-1.12-3.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libidn-1.28-4.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libidn-1.28-4.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libjpeg-turbo-1.2.90-8.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libjpeg-turbo-1.2.90-8.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libmnl-1.0.3-7.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libmnl-1.0.3-7.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libmount-2.23.2-65.el7_9.1.x86_64.rpm](https://vault.centos.org/7.9.2009/updates/x86_64/Packages/libmount-2.23.2-65.el7_9.1.x86_64.rpm) | CentOS Vault 7.9 Updates |
| [libnetfilter_conntrack-1.0.6-1.el7_3.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libnetfilter_conntrack-1.0.6-1.el7_3.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libnfnetlink-1.0.1-4.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libnfnetlink-1.0.1-4.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libpng-1.5.13-8.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libpng-1.5.13-8.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libpwquality-1.2.3-5.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libpwquality-1.2.3-5.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libselinux-2.5-15.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libselinux-2.5-15.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libselinux-python-2.5-15.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libselinux-python-2.5-15.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libselinux-utils-2.5-15.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libselinux-utils-2.5-15.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libsemanage-2.5-14.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libsemanage-2.5-14.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libsemanage-python-2.5-14.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libsemanage-python-2.5-14.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libsepol-2.5-10.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libsepol-2.5-10.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libsmartcols-2.23.2-65.el7_9.1.x86_64.rpm](https://vault.centos.org/7.9.2009/updates/x86_64/Packages/libsmartcols-2.23.2-65.el7_9.1.x86_64.rpm) | CentOS Vault 7.9 Updates |
| [libstdc++-4.8.5-44.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libstdc++-4.8.5-44.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libtasn1-4.10-1.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libtasn1-4.10-1.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libtool-ltdl-2.4.2-22.el7_3.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libtool-ltdl-2.4.2-22.el7_3.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libuser-0.60-9.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libuser-0.60-9.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libutempter-1.1.6-4.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libutempter-1.1.6-4.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libuuid-2.23.2-65.el7_9.1.x86_64.rpm](https://vault.centos.org/7.9.2009/updates/x86_64/Packages/libuuid-2.23.2-65.el7_9.1.x86_64.rpm) | CentOS Vault 7.9 Updates |
| [libverto-0.2.5-4.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libverto-0.2.5-4.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libXau-1.0.8-2.1.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libXau-1.0.8-2.1.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libxcb-1.13-1.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libxcb-1.13-1.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [libxml2-2.9.1-6.el7_9.6.x86_64.rpm](https://vault.centos.org/7.9.2009/updates/x86_64/Packages/libxml2-2.9.1-6.el7_9.6.x86_64.rpm) | CentOS Vault 7.9 Updates |
| [libxslt-1.1.28-6.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/libxslt-1.1.28-6.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [logrotate-3.8.6-19.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/logrotate-3.8.6-19.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [lua-5.1.4-15.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/lua-5.1.4-15.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [lz4-1.8.3-1.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/lz4-1.8.3-1.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [mariadb-libs-5.5.68-1.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/mariadb-libs-5.5.68-1.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [ncurses-5.9-14.20130511.el7_4.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/ncurses-5.9-14.20130511.el7_4.x86_64.rpm) | CentOS Vault 7.9 Base |
| [ncurses-base-5.9-14.20130511.el7_4.noarch.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/ncurses-base-5.9-14.20130511.el7_4.noarch.rpm) | CentOS Vault 7.9 Base |
| [ncurses-libs-5.9-14.20130511.el7_4.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/ncurses-libs-5.9-14.20130511.el7_4.x86_64.rpm) | CentOS Vault 7.9 Base |
| [OpenIPMI-2.0.27-1.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/OpenIPMI-2.0.27-1.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [OpenIPMI-libs-2.0.27-1.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/OpenIPMI-libs-2.0.27-1.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [OpenIPMI-modalias-2.0.27-1.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/OpenIPMI-modalias-2.0.27-1.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [openldap-2.4.44-25.el7_9.x86_64.rpm](https://vault.centos.org/7.9.2009/updates/x86_64/Packages/openldap-2.4.44-25.el7_9.x86_64.rpm) | CentOS Vault 7.9 Updates |
| [p11-kit-0.23.5-3.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/p11-kit-0.23.5-3.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [p11-kit-trust-0.23.5-3.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/p11-kit-trust-0.23.5-3.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [pam-1.1.8-23.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/pam-1.1.8-23.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [pcre-8.32-17.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/pcre-8.32-17.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [pcre2-10.23-2.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/pcre2-10.23-2.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [perl-5.16.3-299.el7_9.x86_64.rpm](https://vault.centos.org/7.9.2009/updates/x86_64/Packages/perl-5.16.3-299.el7_9.x86_64.rpm) | CentOS Vault 7.9 Updates |
| [perl-Carp-1.26-244.el7.noarch.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/perl-Carp-1.26-244.el7.noarch.rpm) | CentOS Vault 7.9 Base |
| [perl-constant-1.27-2.el7.noarch.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/perl-constant-1.27-2.el7.noarch.rpm) | CentOS Vault 7.9 Base |
| [perl-Encode-2.51-7.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/perl-Encode-2.51-7.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [perl-Exporter-5.68-3.el7.noarch.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/perl-Exporter-5.68-3.el7.noarch.rpm) | CentOS Vault 7.9 Base |
| [perl-File-Path-2.09-2.el7.noarch.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/perl-File-Path-2.09-2.el7.noarch.rpm) | CentOS Vault 7.9 Base |
| [perl-File-Temp-0.23.01-3.el7.noarch.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/perl-File-Temp-0.23.01-3.el7.noarch.rpm) | CentOS Vault 7.9 Base |
| [perl-Filter-1.49-3.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/perl-Filter-1.49-3.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [perl-Getopt-Long-2.40-3.el7.noarch.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/perl-Getopt-Long-2.40-3.el7.noarch.rpm) | CentOS Vault 7.9 Base |
| [perl-HTTP-Tiny-0.033-3.el7.noarch.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/perl-HTTP-Tiny-0.033-3.el7.noarch.rpm) | CentOS Vault 7.9 Base |
| [perl-libs-5.16.3-299.el7_9.x86_64.rpm](https://vault.centos.org/7.9.2009/updates/x86_64/Packages/perl-libs-5.16.3-299.el7_9.x86_64.rpm) | CentOS Vault 7.9 Updates |
| [perl-macros-5.16.3-299.el7_9.x86_64.rpm](https://vault.centos.org/7.9.2009/updates/x86_64/Packages/perl-macros-5.16.3-299.el7_9.x86_64.rpm) | CentOS Vault 7.9 Updates |
| [perl-parent-0.225-244.el7.noarch.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/perl-parent-0.225-244.el7.noarch.rpm) | CentOS Vault 7.9 Base |
| [perl-PathTools-3.40-5.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/perl-PathTools-3.40-5.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [perl-Pod-Escapes-1.04-299.el7_9.noarch.rpm](https://vault.centos.org/7.9.2009/updates/x86_64/Packages/perl-Pod-Escapes-1.04-299.el7_9.noarch.rpm) | CentOS Vault 7.9 Updates |
| [perl-Pod-Perldoc-3.20-4.el7.noarch.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/perl-Pod-Perldoc-3.20-4.el7.noarch.rpm) | CentOS Vault 7.9 Base |
| [perl-Pod-Simple-3.28-4.el7.noarch.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/perl-Pod-Simple-3.28-4.el7.noarch.rpm) | CentOS Vault 7.9 Base |
| [perl-Pod-Usage-1.63-3.el7.noarch.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/perl-Pod-Usage-1.63-3.el7.noarch.rpm) | CentOS Vault 7.9 Base |
| [perl-podlators-2.5.1-3.el7.noarch.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/perl-podlators-2.5.1-3.el7.noarch.rpm) | CentOS Vault 7.9 Base |
| [perl-Scalar-List-Utils-1.27-248.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/perl-Scalar-List-Utils-1.27-248.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [perl-Socket-2.010-5.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/perl-Socket-2.010-5.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [perl-Storable-2.45-3.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/perl-Storable-2.45-3.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [perl-Text-ParseWords-3.29-4.el7.noarch.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/perl-Text-ParseWords-3.29-4.el7.noarch.rpm) | CentOS Vault 7.9 Base |
| [perl-threads-1.87-4.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/perl-threads-1.87-4.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [perl-threads-shared-1.43-6.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/perl-threads-shared-1.43-6.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [perl-Time-HiRes-1.9725-3.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/perl-Time-HiRes-1.9725-3.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [perl-Time-Local-1.2300-2.el7.noarch.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/perl-Time-Local-1.2300-2.el7.noarch.rpm) | CentOS Vault 7.9 Base |
| [pkgconfig-0.27.1-4.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/pkgconfig-0.27.1-4.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [policycoreutils-2.5-34.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/policycoreutils-2.5-34.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [policycoreutils-python-2.5-34.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/policycoreutils-python-2.5-34.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [popt-1.13-16.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/popt-1.13-16.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [procps-ng-3.3.10-28.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/procps-ng-3.3.10-28.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [psmisc-22.20-17.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/psmisc-22.20-17.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [python-IPy-0.75-6.el7.noarch.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/python-IPy-0.75-6.el7.noarch.rpm) | CentOS Vault 7.9 Base |
| [qrencode-libs-3.4.1-3.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/qrencode-libs-3.4.1-3.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [readline-6.2-11.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/readline-6.2-11.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [rpm-4.11.3-48.el7_9.x86_64.rpm](https://vault.centos.org/7.9.2009/updates/x86_64/Packages/rpm-4.11.3-48.el7_9.x86_64.rpm) | CentOS Vault 7.9 Updates |
| [rpm-libs-4.11.3-48.el7_9.x86_64.rpm](https://vault.centos.org/7.9.2009/updates/x86_64/Packages/rpm-libs-4.11.3-48.el7_9.x86_64.rpm) | CentOS Vault 7.9 Updates |
| [scl-utils-20130529-19.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/scl-utils-20130529-19.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [sed-4.2.2-7.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/sed-4.2.2-7.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [setools-libs-3.3.8-4.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/setools-libs-3.3.8-4.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [setup-2.8.71-11.el7.noarch.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/setup-2.8.71-11.el7.noarch.rpm) | CentOS Vault 7.9 Base |
| [shadow-utils-4.6-5.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/shadow-utils-4.6-5.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [shared-mime-info-1.8-5.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/shared-mime-info-1.8-5.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [sqlite-3.7.17-8.el7_7.1.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/sqlite-3.7.17-8.el7_7.1.x86_64.rpm) | CentOS Vault 7.9 Base |
| [tar-1.26-35.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/tar-1.26-35.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [unixODBC-2.3.1-14.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/unixODBC-2.3.1-14.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [ustr-1.0.4-16.el7.x86_64.rpm](https://vault.centos.org/7.9.2009/os/x86_64/Packages/ustr-1.0.4-16.el7.x86_64.rpm) | CentOS Vault 7.9 Base |
| [util-linux-2.23.2-65.el7_9.1.x86_64.rpm](https://vault.centos.org/7.9.2009/updates/x86_64/Packages/util-linux-2.23.2-65.el7_9.1.x86_64.rpm) | CentOS Vault 7.9 Updates |
| [xz-5.2.2-2.el7_9.x86_64.rpm](https://vault.centos.org/7.9.2009/updates/x86_64/Packages/xz-5.2.2-2.el7_9.x86_64.rpm) | CentOS Vault 7.9 Updates |
| [xz-libs-5.2.2-2.el7_9.x86_64.rpm](https://vault.centos.org/7.9.2009/updates/x86_64/Packages/xz-libs-5.2.2-2.el7_9.x86_64.rpm) | CentOS Vault 7.9 Updates |
