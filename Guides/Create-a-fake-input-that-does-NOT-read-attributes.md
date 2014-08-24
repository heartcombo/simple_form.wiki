### Purpose
Sometimes I just need a custom input for extra params
But all the existing inputs read from object's attributes

***

### Code
`app/inputs/fake_input.rb`:
```ruby
class FakeInput < SimpleForm::Inputs::StringInput
  # This method only create a basic input without reading any value from object
  def input(wrapper_options = nil)
    merged_input_options = merge_wrapper_options(input_html_options, wrapper_options)
    template.text_field_tag(attribute_name, nil, merged_input_options)
  end
end
```

Then you can do `<%= f.input :thing, as: :fake %>`

***

### Custom Input for Display

[[Create an "input" just for displaying attribute value]].