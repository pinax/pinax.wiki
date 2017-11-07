Bring a Pinax app into compliance with Django v2.0 by following these general steps:

1. Use an updated `tox.ini` file, as seen in [Converting to CircleCi](https://github.com/pinax/pinax/wiki/Converting-to-CircleCi-and-Codecov).
1. Run `detox` locally to see which test configurations fail and why.

## Common Issues

* Add `on_delete=models.CASCADE` (or some other value) to all `ForeignKey` and `OneToOne` model fields.
* Use (or create) compat.py for import compatibility. See [pinax-notifications compat.py](https://github.com/pinax/pinax-notifications/blob/master/pinax/notifications/compat.py) for example imports, then use `from .compat import reverse` for example.
* Add URL namespacing. Add `app_name = "pinax_notifications"` or similar to urls.py.


As usual before a new release, update the version number. This update is typically a *minor* version upgrade, i.e. from v2.0.4 to v2.1.

See pinax-notifications [pull request #75](https://github.com/pinax/pinax-notifications/pull/75) for an example of these guidelines implemented in the real world.
