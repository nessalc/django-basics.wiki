Welcome to the django-basics wiki!

# Overview

This is a guideline and reference for some things that the Django documentation doesn't cover to my satisfaction, and some code that should bring it all together.

This project is primarily for my own reference, but if anyone else wishes to use it, go ahead. I've put it under the MIT license, which should be appropriate for most, if not all, use cases.

Templates will make use of Bootstrap, JQuery, and JQueryUI. Any other packages used will be noted below.

Eventually this will include most, if not all, of Django's basic tutorial section as well&mdash;the (in)famous "Polls" app and associated tweaks to the admin, etc. I'll make a few minor edits to the templates, but probably not much to the app itself beyond what it looks like by the end of the tutorial.

## Authentication

Django's basic authentication is fine if you expect to have very few users, but managing things for larger groups can be difficult. I will attempt to cover extending the existing user model, replacing it entirely, specifying password details, and (eventually) LDAP authentication.

This section will also cover creating a login page, email "create account" verification, email-based password resets, and logout redirect.

[More...]()

## Time Zones

Django can natively deal with time zones, but sometimes it seems to do things in a funny way. I'll try to explain the quirks as I see them.

## Miscellaneous
### Additional Packages I probably will use by the time I'm done
#### PyPI
- `Pillow`
- `argon2`
- `bcrypt`
- `django-gravatar2`
- `django-markdownx`
- `django-chosen`
- `pytz`
- `python-markdown-math`
- `reportlib`
- `Pygments`

#### NPM
- `chosen-js`
- `autosize`

#### Other
- [`bootstrap`](https://getbootstrap.com)
- [`jQuery`](https://jquery.com)
- [`jQueryUI`](https://jqueryui.com)