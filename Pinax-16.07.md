This follows 16.04 as our second **Pinax distribution**, a simultaneous snapshot of project, app and theme releases that have been tested together.

In **Pinax 16.07**, we've introduced three new apps, an experimental new starter project and made small tweaks and fixes to eight existing apps. 


## New Starter Project

* An experimental **company** (0.1.1) starter project to demonstrate the new **pinax-events** and **pinax-news** apps.


## New Apps

* **pinax-events** (1.0.0) — a simple app for publishing events on your site
* **pinax-messages** (1.0.1) — a Django app for allowing users of your site to send messages to each other
* **pinax-news** (1.0.0) — a simple app for publishing links to news articles on your site


## Updated Demos

* **cloudspotting** (1.0.1 -> 1.1.0)
    * integrated **pinax-messages** for private user-to-user messaging
* **pinax-calendars-demo** (1.0.1 -> 1.1.0)


## Updated Starter Projects

Starter projects were updated to use the latest version of apps.

* **account** (2.3.0 -> 2.4.1)
* **blog** (2.4.0 -> 2.5.1)
* **static** (2.3.0 -> 2.4.1)
* **stripe** (2.3.0 -> 2.4.1)
* **waitinglist** (1.0.0 -> 1.1.1)
* **zero** (2.3.0 -> 2.4.1)

## Updated Apps

* **pinax-announcements** (2.0.3 -> 2.0.4) [changelog](https://github.com/pinax/pinax-announcements/blob/master/docs/changelog.md)
    * doc improvements
* **pinax-blog** (5.0.0 -> 5.0.2) [changelog](https://github.com/pinax/pinax-blog/blob/master/docs/changelog.md)
    * doc improvements
    * pytz upgrade
    * blog_feed error fix
* **pinax-calendars** (1.0.0 -> 1.1.0) [changelog](https://github.com/pinax/pinax-calendars/blob/master/docs/changelog.md)
    * added timezone support for calendar
* **pinax-eventlog** (1.1.1 -> 1.1.2) [changelog](https://github.com/pinax/pinax-eventlog/blob/master/docs/changelog.md)
    * doc improvements
    * wheel release
* **pinax-images** (1.0.0 -> 2.0.0) [changelog](https://github.com/pinax/pinax-images/blob/master/docs/changelog.md)
    * changed access permissions for some views
* **pinax-stripe** (3.1.0 -> 3.2.1) [release notes](https://github.com/pinax/pinax-stripe/blob/master/docs/about/release-notes.md)
    * doc improvements
    * wheel release
    * sites framework now optional
* **pinax-testimonials** (1.0.3 -> 1.0.5) [changelog](https://github.com/pinax/pinax-testimonials/blob/master/docs/changelog.md)
    * doc improvements
* **pinax-webanalytics** (2.0.1 -> 2.0.4) [changelog](https://github.com/pinax/pinax-webanalytics/blob/master/docs/changelog.md)
    * doc improvements


## Updated Themes

* **pinax-theme-bootstrap** (7.8.0 -> 7.10.1)
    * added **pinax-cohorts** templates
    * improved **pinax-stripe** payment method styling
    * added **pinax-messages** templates
    * fixed `copy_from_theme` management command for Python 3
