# Drop and Add Support for Python and Django Versions

For more information about dropping support for Python 2 see "[Porting Python 2 Code to Python 3](https://docs.python.org/3/howto/pyporting.html)." 

Examples provided by @mfonism for dropping Python 2 support in Pinax
* django-user-accounts: https://gist.github.com/mfonism/e12890d34dedc3e4de30efe2d7795184
* pinax-ratings: https://gist.github.com/mfonism/3b68ab55bb637b603c350bf8027b140c

## Python 2/3 Compatibility

Remove ```from __future__``` imports

Remove Python 2 compatibility import statement and decorator(s)

```
python_2_unicode_compatible
```

## ```six```

Remove ```django.utils.six``` imports

```from django.utils.six.moves import cPickle as pickle``` becomes ```import pickle```

## Django

## Class Definition

```class ClassName(object):``` becomes ```class ClassName():```

## ```super```

```super(ClassName, self)``` becomes ```super()```

## Exceptions

## String Formatting

Use ```str.format()``` instead of ```%``` formatting

## Fix Linting

## https://github.com/pinax/pinax-app/pinax/__init__.py

Before

```
from pkgutil import extend_path
__path__ = extend_path(__path__, __name__)  # noqa
```

After

```
from pkgutil import extend_path

__path__ = extend_path(__path__, __name__)  # noqa
```

## https://github.com/pinax/pinax-app/pinax/app/__init__.py

Before

```
import pkg_resources


__version__ = pkg_resources.get_distribution("pinax-<app>").version
```

After

```
import pkg_resources

__version__ = pkg_resources.get_distribution("pinax-<app>").version
```