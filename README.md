# ansible-system_nfs_mount

[![Galaxy Role](https://img.shields.io/badge/galaxy-system_nfs_mount-purple?style=flat)](https://galaxy.ansible.com/lotusnoir/system_nfs_mount)
[![Version](https://img.shields.io/github/release/lotusnoir/ansible-system_nfs_mount.svg)](https://github.com/lotusnoir/ansible-system_nfs_mount/releases/latest)
[![GitHub repo size](https://img.shields.io/github/repo-size/lotusnoir/ansible-system_nfs_mount?color=orange&style=flat)](https://galaxy.ansible.com/lotusnoir/system_nfs_mount)
[![downloads](https://img.shields.io/ansible/role/d/lotusnoir/system_nfs_mount)](https://galaxy.ansible.com/lotusnoir/system_nfs_mount)
[![License](https://img.shields.io/badge/license-Apache--2.0-brightgreen?style=flat)](https://opensource.org/licenses/Apache-2.0)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Description

Install and configure nfs mount points

## Requirements

none

## Supported platforms

| OS | Versions |
|----|----------|
| Ubuntu | jammy, noble, resolute |
| Debian | bullseye, bookworm, trixie |
| Rocky | 8, 9, 10 |
| OracleLinux | 8, 9, 10 |
| RedHat | 8, 9, 10 |

## Benchmark

Mean time spent in the role during its CI tests, in a container. The second run has nothing to change.

| Distribution | First run | Second run | Tests |
|--------------|----------:|-----------:|------:|
| debian11 | 39.8 s | 20.1 s | 1 |
| debian12 | 45.8 s | 19.6 s | 1 |
| debian13 | 57.4 s | 19.4 s | 1 |
| oraclelinux10 | 15.8 s | 5.8 s | 1 |
| oraclelinux8 | 74.7 s | 15.9 s | 1 |
| oraclelinux9 | 52.7 s | 19.6 s | 1 |
| redhat10 | 19.7 s | 4.9 s | 1 |
| redhat8 | 66.4 s | 19.4 s | 1 |
| redhat9 | 40.2 s | 21.2 s | 1 |
| rocky10 | 36.9 s | 5.2 s | 1 |
| rocky8 | 44.4 s | 18.2 s | 1 |
| rocky9 | 117.2 s | 18.5 s | 1 |
| ubuntu22 | 53.0 s | 14.0 s | 1 |
| ubuntu24 | 60.4 s | 17.3 s | 1 |
| ubuntu26 | 48.9 s | 22.9 s | 1 |
| **Mean** | **51.6 s** | **16.1 s** | 15 |

## Role variables

See [variables](/defaults/main.yml) for the full list with raw defaults.

## Examples

```yaml
---
- hosts: system_nfs_mount
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-system_nfs_mount # or lotusnoir.base.system_nfs_mount
```

## License

This project is licensed under Apache License. See [LICENSE](/LICENSE) for more details.

## Author Information

- [Philippe LEAL](https://github.com/lotusnoir)
