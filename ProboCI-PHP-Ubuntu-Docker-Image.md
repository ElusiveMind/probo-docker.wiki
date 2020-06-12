# Probo.CI Docker Images - 20.04 Family

The images built from this repository are developed specifically to be used as Docker images that run the builds for [OpenProbo.ci](https://openprobo.ci). These builds will be incorporated into a future release of [Probo.CI](https://probo.ci).

To use these on your OpenProbo stack, you must pull them prior to starting your services. To pull the latest image, issue the following:

`docker pull mbagnall/probo-lamp:php`

These are currently based on Ubuntu 20.04 images with the additional packages below installed. Versions and updates will come as the images are periodically rebuilt to allow for security and version patching. Follow those changes by periodically reviewing this ReadMe document here or on the [OpenProbo.CI](https://support.openprobo.ci) support and documentation pages.

## Web Server Versions
- Apache 2.4.29 (Default)
  - Apache 2.4.29 Modules Enabled
    - rewrite
    - actions
    - alias
    - deflate
    - dir
    - expires
    - headers
    - mime
    - negotiation
    - setenvif
    - proxy
    - proxy-http

## Database Server Versions
- MySQL 5.7.30
- PostgreSQL 10.12

## PHP Versions Supported

PHP is installed from the `ondrej/php` PPA repository, https://launchpad.net/~ondrej/+archive/ubuntu/php.

- PHP 5.6 (Deprecated)
- PHP 7.0
- PHP 7.1
- PHP 7.2 (Default) **
  - PHP 7.2 Extension Packages Installed
    - php7.2-bcmath
    - php7.2-bz2
    - php7.2-cli
    - php7.2-common
    - php7.2-curl
    - php7.2-dba
    - php7.2-dev
    - php7.2-gd
    - php7.2-json
    - php7.2-ldap
    - php7.2-mbstring
    - php7.2-mysql
    - php7.2-opcache
    - php7.2-readline
    - php7.2-soap
    - php7.2-xml
    - php7.2-zip
    - php7.2-pgsql
    - php-memcached
    - libapache2-mod-php7.2
    - php-redis
    - php-imagick
    - php-pear
- PHP 7.3*
- PHP 7.4.6*

\* mcrypt not available on PHP versions beyond 7.1 due to security deprecation. Please adjust relevant code to be able to test on PHP 7.2 or higher.

\** As versions of PHP are deprecated, the default version of PHP will change accordingly. Please watch the [OpenProbo.CI](https://support.openprobo.ci) support mailing list for announcements on this and other changes to the default probo images as developments are made.

## Language Versions
- Node 12.18.0
- Ruby 2.5.1p57

## Solr Version

- Apache Solr 6.x (Default)
  - Search API Solr module installed for Drupal 7 and Drupal 8.
  - Default Solr cores available for Drupal 7 and Drupal 8.
    - drupal7
    - drupal8

## Additional Packages and Tools

The following packages and tools have been installed to all Probo Images to allow for additional functionality on images for building and testing web applications out of the box.


| daemon | version | | daemon   | vpersion  |
|:-------|---------:|-|:---------|---------:|
|bundler |2.1.4    | | composer | 1.10.6   |
|cpanm   |1.7043   | | curl     | 7.58.0   |
|drush   |8 (PHP 5.6, 7.0, 7.1 and 7.2| | drush | 10.2.2 (PHP 7.2, 7.3, and 7.4)|
|git|2.17.1| | google-chrome-stable | 83.0.4103.97|
|grunt-cli|1.3.2| |gulp-cli|2.3.0|
|imagemagick|3.4.4| |lighthouse|6.0.0|
|memcached|1.5.6| |mailcatcher|0.7.1|
|nano|2.9.3| |netcat-openbsd|
|npm|6.14.4| |ntpd|
|openjdk-8-jre|1.8.0_262| |rails|6.0.3.1|
|redis-server|4.0.9| |compass|1.0.3|
|sendmail| |vim|8.0|
|wget|1.19.4| |wp-cli|2.4.0|
|yarn|1.22.4| |zip|3.0|
