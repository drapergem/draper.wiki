In order to have path helpers available in draper helper (`h`), add the following code to an initializer (config/initializers/draper.rb):

```ruby
module Draper
  class HelperProxy
    include Rails.application.routes.url_helpers
    default_url_options[:host] = ::Rails.application.routes.default_url_options[:host]
  end
end
```

and under `config/environments/development.rb` and **all other environment files**, add

```ruby
routes.default_url_options = { host: "local.dev.com", port: 3000 }
```


To mix Rails, Draper, Rabl and Grape together, see also [https://github.com/nesquena/rabl/wiki/Using-Rabl-with-Grape](https://github.com/nesquena/rabl/wiki/Using-Rabl-with-Grape)

And add to your Grape module:

```ruby
represent Draper::Decorator, with: RablPresenter
represent Draper::CollectionDecorator, with: RablPresenter
```