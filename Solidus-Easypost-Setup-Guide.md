## Installation

This goes in your `Gemfile`:
```ruby
  gem 'solidus_easypost'
```

This goes in your terminal:
```ruby
  rake railties:install:migrations
  rake db:migrate
```

This goes into a new file called `config/initializers/easy_post.rb`:
```ruby
  EasyPost.api_key = 'YOUR_API_KEY_HERE'
```

To enable DDP, place this in the file `config/initializers/easy_post.rb`:
```ruby
  Spree::Easypost::Config.ddp_enabled = true
```

We also have the below configurations available.
```ruby
Spree::Easypost::Config.api_enabled = true # default
Spree::Easypost::Config.address_verification_enabled = false # default
Spree::Easypost::Config.verify_strict_enabled = false # default
```
