_If you are seeing this page, it is likely that you are updating a Rails application to SimpleForm 2.0. But don't fear, upgrading takes no more than 2 minutes and just requires you to update your configuration file (usually at `config/initializers/simple_form.rb`). Keep reading for more information._

SimpleForm 2.0 ships with a new wrappers syntax which is more flexible and powerful. The new syntax looks like this:

    config.components :tag => :div, :class => :input,
                      :error_class => :field_with_errors do |b|
      b.use :placeholder
      b.use :label_input
      b.use :hint,  :tag => :span, :class => :hint
      b.use :error, :tag => :span, :class => :error
    end

All the options given to `config.components` above are used to wrap all the components at once. Below follows an example on how to update to the new syntax.

## Example

Imagine your application using SimpleForm 1.x has the following configuration:

    SimpleForm.setup do |config|
      config.components = [ :placeholder, :hint, :label_input, :error ]
      config.wrapper_tag = :p
      config.wrapper_error_class = :fieldWithErrors
      config.hint_class  = :inputHint
      config.error_class = :inputError
    end

It should be rewritten using the new syntax as follows (notice how the configuration values become options in the new syntax):

    config.components :tag => :p, :class => :input,
                      :error_class => :fieldWithErrors do |b|
      b.use :placeholder
      b.use :label_input
      b.use :hint,  :tag => :span, :class => :inputHint
      b.use :error, :tag => :span, :class => :inputError
    end

You should also remove the following methods from your configuration file: `wrapper_tag=`, `wrapper_class=`, `wrapper_error_class=`, `error_tag=`, `error_class=`, `hint_tag=` and `hint_class=`.