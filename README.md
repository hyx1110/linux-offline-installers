# Linux x86_64 离线安装包

## 点击直接下载

- [下载 Python 3.13.18 Standalone（Linux x86_64 GNU，约 64.5 MiB）](https://github.com/hyx1110/linux-offline-installers/releases/download/linux-x86_64-20261215/cpython-3.13.18%2B20261211-x86_64-unknown-linux-gnu-install_only.tar.gz)
- [下载 Zabbix 5.0.47 一键离线包（EL7 x86_64，约 138 MiB）](https://github.com/hyx1110/linux-offline-installers/archive/refs/tags/zabbix-5.0.47-el7-files.zip)

Zabbix 的 ZIP 由 GitHub 打包，解压后打开内层的 `Zabbix-5.0.47-EL7-x86_64-offline` 文件夹，里面有安装说明、RPM、来源清单和逐文件 SHA-256。

Python 的 SHA-256：`edb354775570823a7f1e9beb417e53fa74463e194540178808eb6392bce02277`。如果公开库的链接不通，也可[从 Astral 上游直接下载](https://github.com/astral-sh/python-build-standalone/releases/download/20261211/cpython-3.13.18%2B20261211-x86_64-unknown-linux-gnu-install_only.tar.gz)。

适用于离线安装测试。Python 包检查到的最高 glibc 符号版本为 2.17，未在目标 RHEL 7.9 服务器上实装验证。第三方软件按各自上游许可提供。
