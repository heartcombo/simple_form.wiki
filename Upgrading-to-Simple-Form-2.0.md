SimpleForm 2.0 ships with a new wrappers syntax which is more flexible and powerful. If your components were defined as:

    config.components = [ :placeholder, :label_input, :hint, :error ]

In SimpleForm 2.0 they should be defined as:

    config.components :tag => :div, :class => :input,
                      :error_class => :field_with_errors do |b|
      b.use :placeholder
      b.use :label_input
      b.use :hint,  :tag => :span, :class => :hint
      b.use :error, :tag => :span, :class => :error
    end

All the options given to the `config.components` are used to wrap all the components at once. The new syntax also allows custom wrappers:

    config.components do |b|
      b.use :placeholder
      b.use :maxlength
      b.use :label_input
      b.use :tag => :div, :class => "separator" do |ba|
        ba.use :hint,  :tag => :span, :class => :hint
        ba.use :error, :tag => :span, :class => :error
      end
    end

With the new syntax, the following config methods were also deprecated: `wrapper_tag=`, `wrapper_class=`, `wrapper_error_class=`, `error_tag=`, `error_class=`, `hint_tag=` and `hint_class=`.