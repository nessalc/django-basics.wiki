# Extending User Model

The basic model contains five fields: `username`, `password`, `email`, `first_name`, and `last_name`. Sometimes this isn't enough. For this, we just need to extend the user model with one of our own. Create a new app (`./manage.py startapp myuser`) and edit `models.py` to include the following:

    from django.db import models
    from django.contrib.auth.models import User
    
    # Create your models here.
    class MyUser(models.Model):
         user = models.OneToOneField(User, on_delete=models.CASCADE)
         age = models.PositiveSmallIntegerField()
         avatar = models.ImageField(blank=True)

Of course, `age` and `avatar` are new required fields when creating a user. You'd want to ensure that your admin page is also updated to deal with these additional fields appropriately.

# Replacing User Model

Often, the desired `username` actually *will* be the `email`. One may or may not care about the `username` field. At this point, you have to write your own User model, and this is rather more involved than the above. Create a new app like before (`./manage.py startapp myuser`) and edit `models.py` to include the following:

    from django.db import models
    from django.contrib.auth.models import AbstractBaseUser

    # Create your models here.
    class MyUser(models.AbstractBaseUser):
        email = models.EmailField(unique=True)
        avatar = models.ImageField(blank=True)
        kudos_points = models.PositiveIntegerField(default=0)
        is_admin = models.BooleanField(default=False)
        is_active = models.BooleanField(default=True)
        USERNAME_FIELD = 'email'
        def __str__(self):
            return self.email
        def get_full_name(self):
            return self.email
        def get_short_name(self):
            return self.email
        def has_perm(self,perm,obj=None):
            return True
        def has_module_perms(self,app_label):
            return True
        @property
        def is_staff(self):
            return self.is_admin

The functions `get_full_name`, `get_short_name`, `has_perm`, and `has_module_perms` are required, as is the property `is_staff`. `__str__` is just very nice to have.
At this point, you'll need to update `settings.py` to add the following line:
    AUTH_USER_MODEL = 'myuser.MyUser'
It's also a good idea to update the database here:
    ./manage.py makemigrations
    ./manage.py migrate

Unfortunately, our new user doesn't have the fields `username`, `email`, `is_staff`, `is_active`, `is_superuser`, `last_login`, and `date_joined`, so we have to build our own UserManager as well. Add the following to `models.py`:

    from django.contrib.auth.models import BaseUserManager
    
    class MyUserManager(BaseUserManager):
        def create_user(self, email, password=None):
            if not email:
                raise ValueError('Users must have an email address')
            user = self.model(
                email=self.normalize_email(email),
            )
            user.set_password(password)
            user.save(using=self._db)
            return user
        def create_superuser(self, email, password):
            user = self.create_user(
                email,
                password=password,
            )
            user.is_admin = True
            user.save(using=self._db)
            return user

***Wait! We're not done!*** Make sure the `MyUserManager` class appears *before* `MyUser`, and add the following to the `MyUser` class:

    objects = MyUserManager()

That's all fine and good, but it's still not useful. You can now run `./manage.py createsuperuser` if you like and log in to the site, but nothing (relevant) will be there. Let's fix that. Edit `admin.py` to include the following:

    from django.contrib import admin
    from django import forms
    from django.contrib.auth.models import Group
    from django.contrib.auth.admin import UserAdmin as BaseUserAdmin
    from django.contrib.auth.forms import ReadOnlyPasswordHashField
    from myuser.models import MyUser

    class UserCreationForm(forms.ModelForm):
        class Meta:
            model = MyUser
            fields = ('email',)
        password1 = forms.CharField(label='Password', widget=forms.PasswordInput)
        password2 = forms.CharField(label='Password confirmation', widget=forms.PasswordInput)
        def clean_password2(self):
            password1 = self.cleaned_data.get("password1")
            password2 = self.cleaned_data.get("password2")
            if password1 and password2 and password1 != password2:
                raise forms.ValidationError("Passwords don't match")
            return password2
        def save(self, commit=True):
            user = super(UserCreationForm, self).save(commit=False)
            user.set_password(self.cleaned_data["password1"])
            if commit:
                user.save()
            return user

    class UserChangeForm(forms.ModelForm):
        password = ReadOnlyPasswordHashField()
        class Meta:
            model = MyUser
            fields = ('email', 'password', 'avatar', 'is_active', 'is_admin',)
        def clean_password(self):
            return self.initial["password"]

    class UserAdmin(BaseUserAdmin):
        form = UserChangeForm
        add_form = UserCreationForm
        list_display = ('email', 'is_admin')
        list_filter = ('is_admin',)
        fieldsets = (
            (None, {'fields': ('email', 'avatar', 'password')}),
            ('Permissions', {'fields': ('is_admin',)}),
        )
        add_fieldsets = (
            (None, {
                'classes': ('wide',),
                'fields': ('email', 'avatar', 'password1', 'password2')}
            ),
        )
        search_fields = ('email',)
        ordering = ('email',)
        filter_horizontal = ()

    # Register your models here.
    admin.site.register(MyUser, UserAdmin)
    admin.site.unregister(Group)

Eventually, I'll re-register the group, or put it into the user page, but for now it's in the way.

# Password

The latest version of `settings.py` removes the [`PASSWORD_HASHERS`]() variable (or I didn't notice that it wasn't there before), leaving the default settings. This prefers PBKDF2 as the default algorithm, which is perfectly fine, but stronger ones have been developed. Argon2, while not yet proven safe, likely is, and it requires no third-party packages (support is built-in to Django). bcrypt does, but it has a proven track record thus far, so long as the password length is 72 characters or less (likely not an issue for most). Anyway, I modified `settings.py` to add the following:

    PASSWORD_HASHERS = [
        'django.contrib.auth.hashers.Argon2PasswordHasher',
        'django.contrib.auth.hashers.BCryptSHA256PasswordHasher',
        'django.contrib.auth.hashers.BCryptPasswordHasher',
        'django.contrib.auth.hashers.PBKDF2PasswordHasher',
        'django.contrib.auth.hashers.PBKDF2SHA1PasswordHasher',
    ]

The [`AUTH_PASSWORD_VALIDATORS`]() variable appears to be new. There are useful options here to encourage users to pick strong passwords, though more often than not they frustrate users. One can specify similarity to other user attributes (default: `username`, `first_name`, `last_name`, `email`, max_similarity=0.7) a minimum length (default: 8), whether to deny common passwords (default: checks against this list of 1000 common passwords), whether to deny entirely numeric passwords.

I'm perfectly fine with the defaults, so I won't mess with them yet. (Not that I *advocate* short passwords by any means, I just think that restrictions on web services like those I create should not be onerous).

# LDAP Authentication

This is turning out far, far more difficult than anticipated. I haven't been able to bind yet to the server I have to work with. More to come&mdash;hopefully.

# Additional Authentication Methods
## OAuth (Google, Facebook, Microsoft, Twitter, etc.)
## OpenID (Flickr, Google, Amazon, Microsoft, LiveJournal, Wordpress, Yahoo!, Steam, etc.)
## Other (?)

# Logging In

# Logging Out

# Verifying an Account/E-mail

# Resetting a Password
