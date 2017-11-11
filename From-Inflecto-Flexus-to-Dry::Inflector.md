# Migrating from Inflecto/Flexus to Dry::Inflector

`Dry::Inflector` is the successor of the `Inflecto` and `Flexus` gem.

If you're still using `Inflecto` or `Flexus` you should probably benefit migrating your code to `Dry::Inflector`. It's an easy change.

Inflecto provided several class methods like `#camelize`, `#pluralize` and so on.

```ruby
Inflecto.camelize("data_mapper/errors") # => "DataMapper::Errors"
```

You could customize Inflecto behaviour in some manners. Like:

```ruby
Inflecto.pluralize("dog") # => "dogs"

Inflecto.inflections do |inflect|
  inflect.plural(/\z/, "zishes")
end

Inflecto.pluralize("dog") # => "dogzishes"
```

But this could be a source of bugs.

What happens if you require a library that customizes the behaviour of Inflecto?

Suddenly all your application begin to misbehave.

`Flexus` is a fork of `Inflecto` that has some improvements and speed optimizations.

Flexus provided a way to have a per instance configuration. So, each part or library you use can have its own flexus instance. Customizations applied to one of them are not applied to the others.

```ruby
inflector = Flexus.new

inflector.inflections do |inflect|
  inflect.plural(/\z/, "zishes")
end

Flexus.pluralize("dog") # => "dogs"
inflector.pluralize("dog") # => "dogziches"
```

`Dry::Inflector` was going a similar path then `Flexus` and `Inflecto` has merged into it.

`Dry::Inflector` has a focus on immutability. So, if you need a different set of customizations, just fire another `Dry::Inflector` instance with the need customizations.

`Dry::Inflector` is part of `dry-rb`. **[dry-rb](http://dry-rb.org/)** is a vibrant and well maintained ecosystem.

Your current code should probably work out of the box by just firing a `Dry::Inflecto` instance and call the methods you are already used to.

```ruby
require "dry/inflector"

inflector = Dry::Inflector.new

inflector.pluralize("book")    # => "books"
inflector.singularize("books") # => "book"

inflector.camelize("dry/inflector") # => "Dry::Inflector"
inflector.classify("books")         # => "Book"
inflector.tableize("Book")          # => "books"
```

See more at: https://github.com/dry-rb/dry-inflector#usage

Want to talk about?
* https://gitter.im/dry-rb/chat
* https://discourse.dry-rb.org/