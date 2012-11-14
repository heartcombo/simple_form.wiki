### Purpose
Sometimes I just need a custom input for extra params  
But all the existing inputs read from object's attributes  

***

### Code
`app/inputs/fake_input.rb`:
```ruby
class FakeInput < SimpleForm::Inputs::StringInput
  # This method only create a basic input without reading any value from object
  def input
    template.text_field_tag(attribute_name, nil, input_html_options)
  end
end
```

***

### Custom Input for Display
[Another Page](https://github.com/plataformatec/simple_form/wiki/Create-an-%22input%22-just-for-displaying-attribute-value)