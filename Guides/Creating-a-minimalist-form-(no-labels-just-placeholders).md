# Create a minimalist form

Creating a minimalist form, that is a form without labels where the placeholder test contains the label text, is pretty straightforward.

Add a simple_form_extensions.rb file to the lib folder and then put this inside:

```ruby
def minimal_form_for(object, *args, &block)
  options = args.extract_options!
  options[:html] = {:class => "form-horizontal"}
  simple_form_for(object, *(args << options.merge(:builder => MinimalFormBuilder)), &block)
end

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