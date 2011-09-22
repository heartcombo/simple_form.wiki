# Twitter Bootstrap integration

Instructions for (probably half-baked) Twitter Bootstrap integration (SimpleForm 1.5):

1) Create `libs/simple_form/contained_input_component.rb` with the following code:

    module SimpleForm 
      module Components 
        module ContainedInput 
          def contained_input 
            '<div class="input">' + input + (error.nil? ? '' : error) + '</div>'
          end 
        end 
      end 
      module Inputs 
        class Base 
          include SimpleForm::Components::ContainedInput
        end 
      end 
    end

2) In `config/initializers/simple_form.rb`, modify options like this (via http://stackoverflow.com/questions/7198109/rails-using-simple-form-and-integrating-twitter-bootstrap#answer-7300806):

    config.components = [ :label, :contained_input ]
    SimpleForm.wrapper_class = 'clearfix'
    SimpleForm.wrapper_error_class = 'error'
    SimpleForm.error_class = 'help-inline'

3) Add the following to the end of `config/initializers/simple_form.rb` (before the last `end`):

    require 'simple_form/contained_input_component.rb'