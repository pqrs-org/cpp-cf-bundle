[![Build Status](https://github.com/pqrs-org/cpp-cf-bundle/workflows/CI/badge.svg)](https://github.com/pqrs-org/cpp-cf-bundle/actions)
[![License](https://img.shields.io/badge/license-Boost%20Software%20License-blue.svg)](https://github.com/pqrs-org/cpp-cf-bundle/blob/main/LICENSE.md)

# cpp-cf-bundle

Utilities of `CFBundle`.

## Requirements

cpp-cf-bundle depends the following classes.

- [pqrs::cf::url](https://github.com/pqrs-org/cpp-cf-url)

## Install

Copy `include/pqrs` and `vendor/vendor/include` directories into your include directory.

## Refreshing vendored dependencies

Run the following command from the repository root.

```shell
make -C vendor update
```
