# Changelog

## [1.8.2](https://github.com/masterpointio/terraform-aws-ssm-agent/compare/v1.8.1...v1.8.2) (2026-12-17)


### Bug Fixes

* **ci:** run lint and tf-test on pull_request ([#98](https://github.com/masterpointio/terraform-aws-ssm-agent/issues/98)) ([b9e376f](https://github.com/masterpointio/terraform-aws-ssm-agent/commit/b9e376ff9a092fe65dc5208da046fbbf4eeead48))
* pin GitHub Actions to commit SHAs (INT-326) ([#79](https://github.com/masterpointio/terraform-aws-ssm-agent/issues/79)) ([0b99fdc](https://github.com/masterpointio/terraform-aws-ssm-agent/commit/0b99fdc09307f0500ac0927a0714b28efc9a2200))

## [1.8.1](https://github.com/masterpointio/terraform-aws-ssm-agent/compare/v1.8.0...v1.8.1) (2026-01-07)


### Bug Fixes

* correct arch in userdata ([#64](https://github.com/masterpointio/terraform-aws-ssm-agent/issues/64)) ([2ee5b6e](https://github.com/masterpointio/terraform-aws-ssm-agent/commit/2ee5b6e0e065d38159765f3ec25ee09b4f6cd4de))
* update compability tests ([#73](https://github.com/masterpointio/terraform-aws-ssm-agent/issues/73)) ([b0a4f4b](https://github.com/masterpointio/terraform-aws-ssm-agent/commit/b0a4f4b0422f3b60909eb7a5042ea08b64530ad4))

## [1.8.0](https://github.com/masterpointio/terraform-aws-ssm-agent/compare/v1.7.0...v1.8.0) (2025-09-05)


### Features

* support enforcing SSL and encrypted uploads for logs  ([#57](https://github.com/masterpointio/terraform-aws-ssm-agent/issues/57)) ([1d29672](https://github.com/masterpointio/terraform-aws-ssm-agent/commit/1d2967235a1caee6281380a1ccd6d1f53f229f20))

## [1.7.0](https://github.com/masterpointio/terraform-aws-ssm-agent/compare/v1.6.0...v1.7.0) (2025-08-29)


### Features

* add VPC and subnet name support ([#54](https://github.com/masterpointio/terraform-aws-ssm-agent/issues/54)) ([8a3d43c](https://github.com/masterpointio/terraform-aws-ssm-agent/commit/8a3d43c7b239ffc24e9083953bc30e5bcce6e027))

## [1.6.0](https://github.com/masterpointio/terraform-aws-ssm-agent/compare/v1.5.0...v1.6.0) (2025-08-28)


### Features

* allow additional custom IAM policy to attached EC2 role ([#52](https://github.com/masterpointio/terraform-aws-ssm-agent/issues/52)) ([93a7757](https://github.com/masterpointio/terraform-aws-ssm-agent/commit/93a77571a32dab45310d247f20f3e3d75d94e86d))

## [1.5.0](https://github.com/masterpointio/terraform-aws-ssm-agent/compare/v1.4.0...v1.5.0) (2025-08-01)


### Features

* fix deprecation warning ([#47](https://github.com/masterpointio/terraform-aws-ssm-agent/issues/47)) ([dbd82ca](https://github.com/masterpointio/terraform-aws-ssm-agent/commit/dbd82ca66426b6d8ec44c39b442a32a464ed5844))


### Bug Fixes

* auto-detect the root device name from the AMI ([#43](https://github.com/masterpointio/terraform-aws-ssm-agent/issues/43)) ([f8a5316](https://github.com/masterpointio/terraform-aws-ssm-agent/commit/f8a531670ce97f7a98f64a03de4663ace189a7c9))

## [1.4.0](https://github.com/masterpointio/terraform-aws-ssm-agent/compare/v1.3.0...v1.4.0) (2025-05-15)


### Features

* allow configuring of additional security group rules ([#38](https://github.com/masterpointio/terraform-aws-ssm-agent/issues/38)) ([5f9e32d](https://github.com/masterpointio/terraform-aws-ssm-agent/commit/5f9e32deeaf207b4ebf7a8a7a924cf132d3fb44a))


### Bug Fixes

* **gha:** tf test pr target ([#40](https://github.com/masterpointio/terraform-aws-ssm-agent/issues/40)) ([5a2e766](https://github.com/masterpointio/terraform-aws-ssm-agent/commit/5a2e766f9c92f096aa81ca35e22e5b22e80a7230))

## [1.3.0](https://github.com/masterpointio/terraform-aws-ssm-agent/compare/1.2.1...v1.3.0) (2025-01-04)


### Features

* clean up test and test actual logic ([60e09ea](https://github.com/masterpointio/terraform-aws-ssm-agent/commit/60e09eaea366e06809b805cb22dcaa523d8e9d88))
* filter the most recent AMIs ([3b26671](https://github.com/masterpointio/terraform-aws-ssm-agent/commit/3b266719e574bf1e427c74ba31bb7aed1658c68a))
* integration tests with native framework ([04f7d2f](https://github.com/masterpointio/terraform-aws-ssm-agent/commit/04f7d2f4060035a21a8ccdffa3b75dc6817b9fbb))
* lookup for AMI that doesn't contain ECS/EKS agent and packages + enable setting volume size ([#30](https://github.com/masterpointio/terraform-aws-ssm-agent/issues/30)) ([27f1d8a](https://github.com/masterpointio/terraform-aws-ssm-agent/commit/27f1d8a37ee52d704c85b282ef5a9e5af4ff83b1))


### Bug Fixes

* place GHA files to correct dir ([#31](https://github.com/masterpointio/terraform-aws-ssm-agent/issues/31)) ([1855c7e](https://github.com/masterpointio/terraform-aws-ssm-agent/commit/1855c7ea4af8bec22e7eb3439ea7bd772cb87c54))
