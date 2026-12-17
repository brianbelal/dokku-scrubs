### About

Wrapper scripts for [Dokku](https://dokku.com/). Run once on your VPS, and a production ready
website will be running within 5 minutes, powered by Dokku.

#### Features

* WordPress
* Drupal
* Joomla
* Redmine (issue tracking)
* Dolibarr (ERP)
* SSL via Let's Encrypt, live and test certs
* Multiple apps/subdomains on same host
* Deploy apps locally
* Hopefully more soon ;-)

### Requirements

A publicly reachable VPS running either Ubuntu 22.04, 24.04 or 26.04 or Debian 11+ x64

### Installing

On your VPS, run:

```
curl -fsSL https://raw.githubusercontent.com/brianbelal/dokku-scrubs/master/install.sh \
    | DOKKU_SCRUBS_VERSION=develop bash
```

### Usage

The following examples should be self explanatory.

* Set up production ready WordPress site, including also the _www._ subdomain
  alongside the apex domain.
  ```
  dokku-scrubs --app wordpress --domain example.com --wwwsubdomain \
      --letsencrypt --email user@example.com
  ```

* Set up production ready Joomla site, use an older nonstandard version.
  ```
  dokku-scrubs --app joomla --appversion 5.4.2 \
      --domain example.com --letsencrypt --email user@example.com
  ```

* Set up Redmine (excellent open source issue tracker). Use a test certificate for SSL.
  Also, run it as a "secondary" app on a subdomain (for example redmine.example.com) 
  ```
  dokku-scrubs --app redmine --domain example.com --secondary \
      --letsencrypt --email user@example.com --testcert
  ```

* Set up WordPress locally, make it listen on port 8080.
  ```
  dokku-scrubs --app wordpress --local --nginxport 8080
  ```

#### Note about configuring database connection via web installer

Certain apps (for example Drupal), require to configure, among other things,
the database connection via their respective web installer.
This information can be retrieved via, for example, something like:

```
dokku mysql:info drupal-db
```
