# Prerequisites

> Latest version: pecl install openswoole-26.2.0 | composer require openswoole/core:26.2.0

## General Requirements

1. Linux, FreeBSD or MacOS (OS X), Cygwin, WSL
2. Linux kernel version >= 2.3.32
3. For Windows there is Docker and WSL (Windows Subsystem for Linux)
4. PHP version >= 7.4.0
5. GCC version >= 4.8
6. PHP Composer

> Recommend Linux version: Ubuntu 16, CentOS 7 or greater

## PHP Version Dependency

1. OpenSwoole only supports PHP version >= 7.4.0, PHP 8.0+ is recommended
2. OpenSwoole doesn't depend on the PHP extensions like stream, sockets, pcntl, posix, sysvmsg, etc. You simply need to install the basic extensions for core PHP
3. OpenSwoole always aims to support the latest version of PHP

> OpenSwoole supports PHP 8.0 and PHP JIT

## Update your System

Before we start it is best to make sure your system has the latest updates and packages.

For Ubuntu/Debian:

```bash
sudo apt-get update && sudo apt-get upgrade
```

## Linux Systems Requirements

### PHP Language Core

Example for Ubuntu/Debian:

```bash
# Update your server
sudo apt-get update && sudo apt-get upgrade

# Install default PHP package
sudo apt-get install php

# Check installed version and info
php -v
```

### PECL & Compiling From Source

```bash
# Install the GCC Compiler
sudo apt install gcc

# Required for PECL installation and manual OpenSwoole compilation
sudo apt install php-dev

# Main requirements for OpenSwoole and useful packages
sudo apt install openssl
sudo apt install libssl-dev
sudo apt install curl
sudo apt install libcurl4-openssl-dev
sudo apt install libpcre3-dev
sudo apt install build-essential
```

### PHP Extensions

```bash
# Recommended PHP Extensions
sudo apt install php7.4-curl \
                 php7.4-json \
                 php7.4-mysql \
                 php7.4-common

# Useful PHP Extensions
sudo apt install php7.4-bcmath \
                 php7.4-gd \
                 php7.4-intl \
                 php7.4-mbstring \
                 php7.4-opcache \
                 php7.4-xml \
                 php7.4-zip
```

### OpenSwoole Core

```bash
composer require openswoole/core
```

## MacOS

For MacOS you can use [brew](https://formulae.brew.sh/formula/php) to install PHP and then follow along with the Linux requirements.

## Next steps

After you have completed the prerequisites guide you can then install OpenSwoole.
