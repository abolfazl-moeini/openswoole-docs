# How to Install Open Swoole

> Latest version: pecl install openswoole-26.2.0 | composer require openswoole/core:26.2.0

**Important:** Please make sure you have followed the [prerequisites](./prerequisites.md) guide before trying to install Open Swoole.

## Docker

### Installing via Open Swoole Docker

```
docker pull openswoole/swoole
```

## Linux Systems

### Installing via Open Swoole Ubuntu PPA

You can install Open Swoole binary releases via the [Official Open Swoole Ubuntu PPA](https://launchpad.net/~openswoole/+archive/ubuntu/ppa).

#### Install on Ubuntu 20.04 LTS (Focal Fossa)

```bash
apt update
apt install -y software-properties-common && add-apt-repository ppa:ondrej/php -y
apt install -y software-properties-common && add-apt-repository ppa:openswoole/ppa -y
# choose one PHP version:
#apt install -y php7.4-openswoole
#apt install -y php8.0-openswoole
apt install -y php8.1-openswoole
```

#### Install on Ubuntu 22.04 LTS (Jammy Jellyfish)

Similar, use ppa:openswoole/ppa .

### Install Open Swoole on CentOS

Use Remi's RPM repository.

### Installing via PHP PECL

```
# Make sure PECL is available...
sudo apt install php-dev

# Latest release of Open Swoole via PECL
sudo pecl install openswoole
```

Or specific version:

```
sudo pecl install openswoole-26.2.0
```

## Windows

It is recommend to use Ubuntu on WSL.

```bash
wsl --install
```

Then follow Ubuntu instructions inside WSL.

## PECL Configuration Options for Open Swoole

```bash
pecl install -D 'enable-sockets="no" enable-openssl="yes" enable-http2="yes" enable-mysqlnd="yes" enable-hook-curl="yes" enable-cares="yes" with-postgres="yes"' openswoole
```

**Note** The Open Swoole PECL releases is later than the GitHub releases.

## MacOS Systems

```bash
# If you haven't got PHP installed
brew install php

pecl install openswoole
```

Or with MacPorts:

```
sudo port install php-openswoole
```

## Building Open Swoole from source

```bash
cd /tmp && git clone https://github.com/openswoole/ext-openswoole.git && \
    cd ext-openswoole && \
    git checkout v26.2.0 && \
    phpize  && \
    ./configure --enable-openssl \
                --enable-mysqlnd \
                --enable-sockets \
                --enable-http2 \
                --enable-hook-curl \
                --with-postgres \
                --enable-cares && \
    sudo make && sudo make install
```

## Enable Open Swoole extension in PHP

Manually:

Add `extension=openswoole` to your cli php.ini .

Or use phpenmod on Debian/Ubuntu.

## Configuration Parameters

### General Parameters

- `--enable-openssl`
- `--with-openssl-dir`
- `--enable-http2`
- `--enable-hook-curl`
- `--with-postgres`
- `--enable-cares`
- `--enable-mysqlnd`
- `--enable-sockets`
- `--enable-io-uring` (new in 26.2.0, Linux)
- `--enable-debug`, `--enable-debug-log`, `--enable-trace-log`

See the full page on site for details.
