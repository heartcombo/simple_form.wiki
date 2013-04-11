# Create a minimalist form

Creating a minimalist form, that is a form without labels where the placeholder test contains the label text, is pretty straightforward.

`app/helpers/minimal_form_helper.rb`
```ruby
require "minimal_form_builder"

def minimal_form_for(object, *args, &block)
  options = args.extract_options!
  options[:html] = {:class => "form-horizontal"}
  simple_form_for(object, *(args << options.merge(:builder => MinimalFormBuilder)), &block)
end
```

`lib/minimal_form_builder.rb`
```ruby
class MinimalFormBuilder < SimpleForm::FormBuilder
  def input(attribute_name, options = {}, &block)

    options[:placeholder] = attribute_name.to_s.titleize if options[:placeholder].blank?
    options[:label] = false

    super
  end
end
```

The instead of using `simple_form_for` in your views, simply use `minimal_form_for.`  That's it!

Minimal forms are great for mobile and clean interfaces.