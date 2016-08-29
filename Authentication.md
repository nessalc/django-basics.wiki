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
Since the guiding principle behind Django is <abbr title="Don't Repeat Yourself">DRY</abbr>, let's try to do this with as little work as possible, but make it look good in the process.

First things first: add the line below to the appropriate locations in the main `urls.py` file. 

    url(r'^', include('django.contrib.auth.urls')),

Run your test server and visit [http://localhost:8000/login/](http://localhost:8000/login/). Unless you cleverly or accidentally already have an app called `registration` and a template for it called `login.html` in there, you'll run into issues straightaway. There are two solutions. The easy one is to find where Django keeps the admin login form template and copy it for ourselves. We'll do the harder one because it offers far more flexibility.

Now add the following two line in `urls.py` as well, and make sure the url line below comes *before* the line we already stuck in there&mdash;URL matching is a first-matched, only-served operation.

    from django.contrib.auth import views as auth_views

    url(r'^login/$', auth_views.login, {'template_name':'login.html'}),

Now, we need a template. Throw this in the base template directory and name it `login.html`.

    {% extends "base.html" %}
    {% block main_content %}
    {% if form.errors %}
        <p>Your username and password didn't match. Please try again.</p>
    {% endif %}
    {% if next %}
        {% if user.is_authenticated %}
            <p>Your account doesn't have access to this page. To proceed, please login with an account that has access.</p>
        {% else %}
            <p>Please login to see this page.</p>
        {% endif %}
    {% endif %}
    {{ form }}
    {% endblock main_content %}

Now visit [http://localhost:8000/login/](http://localhost:8000/login/). Looks a lot better, but it's missing some important ingredients! No "Submit" button, no form action...turns out the `{{ form }}` tag only generates the necessary widgets, not the form itself. And we certainly don't have the "looks good" bit down yet. You can change the template tag (I don't think this is actually called a template tag, but I don't know what the proper name is) to `{{ form.as_p }}` or `{{ form.as_table }}` or `{{ form.as_ul }}` for variations on the theme, but it's mostly the same. Let's break things up a bit, though. Replace that with this:

    <form method="post" action="{% url 'login' %}">
        {% csrf_token %}
        <table>
            <tr>
                <td>{{ form.username.label_tag }}</td>
                <td>{{ form.username }}</td>
            </tr>
            <tr>
                <td>{{ form.password.label_tag }}</td>
                <td>{{ form.password }}</td>
            </tr>
        </table>
        <input type="submit" value="login" />
        <input type="hidden" name="next" value="{{ next }}" />
    </form>
    <p><a href="{% url 'password_reset' %}">Lost password?</a></p>

You can read about the [CSRF token](https://docs.djangoproject.com/en/1.10/ref/csrf/) yourself. This bit is more explicit about where fields go, which is very nice, and it adds the required bits like a submit button and form action but it still, in my opinion, doesn't look good. The `base.html` file includes all kinds of stuff for using Bootstrap, so we're going to help it along here.

Change the form so it looks like this, and I'll walk you through it.

    <form class="form-signin" method="post" action="{% url 'login' %}">
        {% csrf_token %}
        <h2 class="form-signin-heading">Please sign in</h2>
        <label for="{{ form.username.id_for_label }}" class="sr-only">{{ form.username.label }}</label>
        <input type="email" maxlength="254" id="{{ form.username.id_for_label }}" name="{{ form.username.name }}" placeholder="{{ form.username.label }}" class="form-control" required autofocus />
        <label for="{{ form.password.id_for_password }}" class="sr-only">{{ form.password.label }}</label>
        <input type="password" id="{{ form.password.id_for_password }}" name="{{ form.password.name }}" class="form-control" placeholder="{{ form.password.label }}" required />
        <button class="btn btn-lg btn-primary btn-block" type="submit" value="login">Sign in</button>
        <input type="hidden" name="next" value="{{ next }}" />
        <p style="text-align:center;"><a href="{% url 'password_reset' %}">Forget your password?</a></p>
    </form>

CSS is now in charge of all the positioning, and I'm taking control over 99% of the form construction. There are different ways of doing this, and I may explore those later, but this does a good job to start. The [Forms API](https://docs.djangoproject.com/en/1.10/ref/forms/api/) has the details, but let's keep it simple. The template tag `{{ form.username.id_for_label }}`, in this case, happens to be "id_username". The `for` attribute of the `label` HTML tag needs to match the `id` of the `input` HTML tag. The `input` tag needs a `name` attribute or the input won't be matched to any, well, name, so I use `{{ form.username.name }}` which is "username". Finally, I use as the text of the label (were it to be displayed) and the placeholder text `{{ form.username.label }}` which is "Email". Setting up the classes as above, with a bit of extra CSS magic (see source for details) gives a nice looking, functional form!

One more problem, though: what happens when you log in? If you have visited the login page directly, the default landing page afterwards is `/accounts/profile/`. Again, unless you're extremely lucky or un, this doesn't exist.

Add the following in your `settings.py` file:

    LOGIN_REDIRECT_URL = '/polls/'

Problem solved!

# Logging Out

This initially seems simple enough. Having done the login thing (see above), visit [http://localhost:8000/logout/](http://localhost:8000/logout/). You get a nice page from Django's built-in administration interface, and clicking the "Log in again" link takes you to the *admin* login page, not the one we just created. We can change that template as well.

Back to the main `urls.py` file, add this line:

    url(r'^logout/$', auth_views.logout, {'template_name':'logout.html'}),

just below the login line. We don't need much at all for this template, though. I put the following in my logout main_content block:

    <div class="form-signin">
        <h2>Thank you</h2>
        <p>Thank you for visiting the website.</p>
        <p><a href="{% url 'login' %}">Log in again?</a></p>
    </div>

Already done!

Another option, though, and this didn't seem to be reliable in older versions of Django (at least for me), is to add to the `settings.py` file something like the following:

    LOGOUT_REDIRECT_URL = '/polls/'

You'll still need something in the `urls.py` file, otherwise other options may override your wishes.

Alternatively still, if the `urls.py` file reads like the following, a logout will automatically redirect to the login page:

    url(r'^logout/$', auth_views.logout_then_login),

# Creating/Verifying an Account/E-mail

Okay, the superuser can log in, but no one else yet can create an account. The superuser must do that from the admin interface. If the userbase is going to be small, this may not be an issue, but if you want to deploy this across a large company, or an Internet application to the world, one person cannot be in charge of manually adding users&mdash;the users will want, even need, to be able to create accounts themselves. This, unfortunately, is a little bit trickier, though for the sake of security, creating a new user shouldn't necessarily be a *simple* process.

Because it can, and will, get slightly tedious, I'm going to move some of our url configuration to the `myuser` "app":

    url(r'^account/', include('myuser.urls')),

A few other things need to be edited. See the code for details.

The important idea is creating a form to create a new user. Since, at least in our example, we have a custom user model, it's a bit more work getting things in place. First, we need a form. Just to keep things organized, create the file `forms.py` in the `myuser` directory and add the following:

    from django import forms
    from django.contrib import admin
    from .models import MyUser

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

Now, in `views.py`, add the following:

    from django.shortcuts import render
    from django.http import HttpResponseRedirect
    from .forms import UserCreationForm
    
    def register_user(request):
        if request.method=='POST':
            form=UserCreationForm(request.POST)
            if form.is_valid():
                form.save()
                return HttpResponseRedirect('/account/login/')
        else:
            form=UserCreationForm()
        return render(request,'myuser/register.html',{'form':form})

The final step is creating the `register.html` template. It can be extremely simple:

    <form method="post" action="{% url 'myuser:register' %}">
    {% csrf_token %}
    {{ form }}
    <input type="submit" />
    </form>

Is all that's strictly necessary, but we're trying to make it look good, too. Take a look at the code, or try to roll your own based on the login template form earlier. I also added one more thing: a link:

    <a href="{% url 'myuser:password_reset' %}">Forgot your password?</a>

I'll cover that in the next section. There are a couple of annoying things about this that we can fix. The first is, after creating a user, it's entirely possible that you want to log this user in immediately instead of dropping them back to the login page (you might wish to restrict permissions until a user is verified, of course, but that's another topic). We can do that!

If you were paying attention to the code of the `save` method in `UserCreationForm`, it returns the `MyUser` object, which we need to log someone in. Change the `form.save()` line to `user=form.save()`, and add a line after that:

    login(request,user)

We still, of course, need to refer to the `login` method, which is in `django.contrib.auth`, so add

    from django.contrib.auth import login

to the top of the file. Now you can change your redirect to `'/polls/'` instead of the login page!

There's one more detail to make the site professional and courteous: email confirmation. I get "inundated" with emails from large corporations who have neglected this and have customers whose email addresses are pointing to mine instead of the correct one. Joni, Jackie, John, Johann, and more, from Chicago, Texas, Arizona, Toronto, even South Africa. I'm certain mine is far from the worst, and I feel the pain of those with more common sobriquets like "John Smith" or "مُحَمَّد‎王" who are constantly unsubscribing from lists addressed to others, that they never subscribed to in the first place. "Oh, thank you for reminding me that my Mazda is due for service. Now if I *owned* a Mazda or if your shop wasn't 1700 miles away that might be useful..."

So, confirm those email addresses! Here's how:

First of all, we need a server to send these messages. If you run your own SMTP server, great! On the same machine serving the website? Even better! Most of the time, though, it'll need to use something external. Modify your settings as necessary with [these variables](https://docs.djangoproject.com/en/1.10/ref/settings/#email-host) in your `settings.py` file. For development, though, you may want to do [something else](https://docs.djangoproject.com/en/1.10/topics/email/#configuring-email-for-development). I ran the Python SMTPD on the console, like so (and as shown on the above page):

    python -m smtpd -n -c DebuggingServer localhost:1025

Add this to your `myuser/views.py` file:

    from django.core.mail import send_mail

And, before or after the `login` call, insert

    send_mail('subject','message','from@example.com',[form.cleaned_data['email']],fail_silently=False)

Eventually you'll probably *want* it to fail silently, but not while we're figuring things out.

Test the registration page again, preferably using an email address you control (don't spam your friends and colleagues), and see what happens. If you're using an *actual* SMTP server, the message will come through, but it will be in plain text. Sometimes this is a good thing. It certainly keeps things simple here, but if we want a professional result, let's send HTML with a plain-text fallback. Instead of importing `send_mail`, import `EmailMultiAlternatives`. The message itself will wind up being a bit more complex, so let's break things up:

    email = form.cleaned_data['email']
    subject, from_addr, to_addr_list = 'subject','from@example.com',[email]
    plain_text_message = 'This is an *important* message.'
    html_message = '<p>This is an <em>important</em> message.</p>'
    message = EmailMultiAlternatives(subject,plain_text_message,from_addr,to_addr_list)
    message.attach_alternative(html_message,'text/html')
    message.send()

Try the registration page yet again. If you're using an *actual* SMTP server, you *should* see the HTML version of the message. If you're using the console, you'll see both the text and HTML versions, and find out such messages are *actually* sent (quite interesting, in my opinion).

Okay, we're sending emails, but nothing is happening with them&mdash;they provide no input to the website as to whether or not this account is the correct one. We're going to have to make a few other tweaks. First, we need a random authentication key. Add this to `views.py`:

    import hashlib
    import random
    from django.utils import timezone
    import datetime

And after validating the form,

    activationkey=hashlib.sha1(str(random.random()).encode('utf8')).hexdigest()[:5]
    keyexpiration=timezone.now()+datetime.timedelta(days=2)

Finally, add the activation key to the message:

    plain_text_message = 'This is an *important* message.\n\nYour activation key is '+activationkey
    html_message = '<p>This is an <em>important</em> message.</p><p>Your activation key is '+activationkey+'</p>'

You can make the key itself as complicated as you want, but random is good, and if you expect to have a lot of visitors, a longer key might be better (please be reasonable, though). Where do we store this, though? The user model is a good place, so it stays attached to the appropriate individual.  Stick these in your user model:

    activation_key = models.CharField(max_length=16,editable=False,blank=True)
    key_expiration = models.DateTimeField(editable=False,null=True)

And add this method to the user:

    def set_activation(self,key,expiration):
        self.activation_key=key
        self.key_expiration=expiration

In your `views.py` page, add

    user.set_activation(activationkey,keyexpiration)
    user.save()

after `user=form.save()` to update the user with this additional info.

Update the associated table. Try your registration page once more and see what happens. We're almost there! This doesn't actually *mean* anything yet, as it currently has no bearing on permissions or anything else. If you want to prevent the user from logging in until he's "activated", you can include `user.is_active = False` before `user.save()`, but note that inactive users cannot log in, so you'd have to change that as well.

We need a new form for activation. This could be done entirely through a view, and a complicated URL with GET parameters, etc. (which is nice for the end user), but I'm making it simple for *me* for now. Add this to your `myuser/forms.py`:

    class UserActivationForm(forms.Form):
        email=forms.EmailField(label='Email')
        key=forms.CharField(label='Activation Key',max_length=16)

this to your `myuser/urls.py`:

    url(r'^activate/$', views.activate_user, name='activate'),

and this to `myuser/views.py`:

    def activate_user(request):
        if request.method=='POST':
            form=UserActivationForm(request.POST)
            if form.is_valid():
                email=form.cleaned_data['email']
                key=form.cleaned_data['key']
                user=MyUser.objects.get(email=email)
                if user.activation_key==key and timezone.now() <= user.key_expiration:
                    user.kudos_points+=1
                    user.activation_key=''
                    user.key_expiration=None
                    user.save()
                    return HttpResponseRedirect('/polls/')
        else:
            form=UserActivationForm()
        return render(request,'myuser/activate.html',{'form':form})

Adjust this with `user.is_active=True` if you need to; add authentication and login here as well if that's your preference. Copy my `activate.html` or make your own with what you've seen so far.

And give the whole thing a whirl! I'll leave streamlining this for your end user as an exercise for you. 

# Resetting a Password

Back to the login page. If you click on the "Forgot your password?" link, you'll wind up with an error page. Notice that it's actually for `/password_reset_done/` instead of `/password_reset/`. The problem is, we've buried our password reset page names in the `myuser` namespace. The simplest thing to do is stick the following lines back in the `/mysite/urls.py` file:

    url(r'^account/password_reset_done/$', auth_views.password_reset_done, name='password_reset_done'),
    url(r'^account/password_reset_confirm/(?P<uidb64>[0-9A-Za-z_\-]+)/(?P<token>[0-9A-Za-z]{1,13}-[0-9A-Za-z]{1,20})/$', auth_views.password_reset_confirm, name='password_reset_confirm'),
    url(r'^account/password_reset_complete/$', auth_views.password_reset_complete, name='password_reset_complete'),

It works, but it's not elegant. So let's fix that!

There are a couple of things we can do to mitigate our issue. First, `auth_views.password_reset_done` and the rest are being deprecated, so we can go ahead and replace that with these, and in the `myuser/urls.py` file:

    url(r'^password_reset/$', auth_views.PasswordResetView.as_view(), name='password_reset'),
    url(r'^password_reset_done/$', auth_views.PasswordResetDoneView.as_view(), name='password_reset_done'),
    url(r'^password_reset_confirm/(?P<uidb64>[0-9A-Za-z_\-]+)/(?P<token>[0-9A-Za-z]{1,13}-[0-9A-Za-z]{1,20})/$', auth_views.PasswordResetConfirmView.as_view(), name='password_reset_confirm'),
    url(r'^password_reset_complete/$', auth_views.PasswordResetCompleteView.as_view(), name='password_reset_complete'),

I could have fixed the error messages from the other one a different way, but we need to look forward. Django does a better job with this set than the previous of keeping its templates straight, and it "just works", but the templates a) don't fit our Bootstrap aesthetic, and b) there are still a couple of errors lurking around. Before, if we wanted to pass templates to the views, we would specify a `kwargs` dict before name such as:

    {'template_name':'myuser/password_reset.html'}

but we've upgraded to class-based views, so these are passed in slightly differently:

    url(r'^password_reset/$', auth_views.PasswordResetView.as_view(template_name='myuser/password_reset.html',email_template_name='myuser/password_reset_email.html'), name='password_reset'),
    url(r'^password_reset_done/$', auth_views.PasswordResetDoneView.as_view(template_name='myuser/password_reset_done.html'), name='password_reset_done'),
    url(r'^password_reset_confirm/(?P<uidb64>[0-9A-Za-z_\-]+)/(?P<token>[0-9A-Za-z]{1,13}-[0-9A-Za-z]{1,20})/$', auth_views.PasswordResetConfirmView.as_view(template_name='myuser/password_reset_confirm.html'), name='password_reset_confirm'),
    url(r'^password_reset_complete/$', auth_views.PasswordResetCompleteView.as_view(template_name='myuser/password_reset_complete.html'), name='password_reset_complete'),

Now we can put our templates in place, all very similar to previous templates. If you're curious as to what the form input boxes are called for these built-in forms and don't care to examine the Django source code, create the simplest template of all and look at the HTML source for `{{ form }}`.

But wait! The `reverse` method still thinks our templates are buried in the wrong location, and it doesn't go looking under apps by itself. We have to point this out. Add `success_url=reverse_lazy('myuser:password_reset_done')` to the `PasswordResetView.as_view()` arguments, and `success_url=reverse_lazy('myuser:password_reset_complete')` to the arguments for `PasswordResetConfirmView.as_view()`. You'll also have to add `from django.urls import reverse_lazy` to your `urls.py`.

Ensure that your form `action` attributes are properly set, if they need to be set at all&mdash;leaving it out will mean the form will submit to the same url, which in Django is usually what we want.

The only thing left from `django.contrib.auth` is the password changing forms. These are essentially derivative of what we just did, so I'll let you look at my code for the details.

Also, something I realized that I had forgotten: `LOGIN_URL` needs to be specified in `mysite/settings.py` as `/account/login/`.