Welcome to the django-basics wiki!

# Overview

This is a guideline and reference for some things that the Django documentation doesn't cover to my satisfaction, and some code that should bring it all together.

This project is primarily for my own reference, but if anyone else wishes to use it, go ahead. I've put it under the MIT license, which should be appropriate for most, if not all, use cases.

Templates will make use of Bootstrap, JQuery, and JQueryUI. Any other packages used will be noted below.

## Authentication

Django's basic authentication is fine if you expect to have very few users, but managing things for larger groups can be difficult.

I will attempt to cover extending the existing user model, replacing it entirely, specifying password hashing, and LDAP authentication.

### Extending User Model

### Replacing User Model

### Password Hashing

### LDAP Authentication

## Time Zones

Django can natively deal with time zones, but sometimes it seems to do things in a funny way. I'll try to explain the quirks as I see them.
