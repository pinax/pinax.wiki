## Table of Contents

## Overview of How Pinax Works

### Pinax Package Architecture

Pinax uses a helper class called [django-appconf](https://django-appconf.readthedocs.io) to handle Django app packaging defaults "gracefully."

## Commands

### Migrate

All apps that have models should include `makemigrations.py`. 

<!--
Instructions are needed for how to use `makemigrations.py`
-->

Run an app's migrations to create database tables:

```shell
    $ python manage.py migrate <app>
```

Run a project's migrations:

```shell
    $ python manage.py migrate
```

### Run Unit Tests

All apps should include `runtests.py`. 

Run the app's tests:

```shell
    $ python manage.py runtests.py
```

### Run Supported Versions Matrix 

If you are preparing an app for a new release, you might also need to test the supported versions matrix. This can usually be done by running the Makefile.

All apps should include `Makefile`. 

Run the `Makefile`:

```shell
    $ Make
```