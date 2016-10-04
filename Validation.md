# Validation

It took me hours to find the answer, so I'm leaving it here for posterity.

How do you validate a form based on the currently logged-in user? It's harder than it might sound. When I first embarked on my quest to find how to do this, I figured that such a presumably common task would be baked in somewhere, but that turned out not to be the case. Since, however, it's only 7 lines of "extra" code, no one has (as far as I can tell) improved it.

In `views.py`:

    class ModelEdit(UpdateView):
        model=MyModel
        form_class=ModelForm
        def get_form_kwargs(self):
            kwargs=super(ModelEdit,self).get_form_kwargs()
            kwargs['user']=self.request.user
            return kwargs

In 'forms.py`:

    class ModelForm(forms.ModelForm):
        class Meta:
            model=MyModel
            fields='__all__' #replace with appropriate fields
        def __init__(self,*args,**kwargs):
            self.user=kwargs.pop('user',None)
            super(ModelForm,self).__init__(*args,**kwargs)

Now you can use `self.user` in the `clean` method of the form all you want! The `get_form_kwargs` and `__init__` methods are all that's necessary.