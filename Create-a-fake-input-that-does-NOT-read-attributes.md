### Purpose
Sometimes I just need a custom input for extra params  
But all the existing inputs read from object's attributes  
So I write this custom input class & save it as `app/inputs/fake_input.rb`

### Code
```ruby
class FakeInput < SimpleForm::Inputs::StringInput
  # This method only create a basic input without reading any value from object
  def input
    template.text_field_tag(attribute_name, nil, input_html_options)
  end
end
```

### Custom Input for Display
P.S. I also want a custom input for display purpose  
Something like the on in this [answer](http://stackoverflow.com/questions/9237612/when-using-simple-form-in-rails-how-can-i-use-it-just-to-show-data-for-some-of)  

Problems:  
1. But it still has all the required class and hints, I want them gone  
2. Sometimes I want to set a custom content, like a link to password changing page

I might write my own later