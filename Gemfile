source "https://rubygems.org"

gem "rails", "~> 8.1.2"

# Asset pipeline
gem "propshaft"

# Database
gem "sqlite3", ">= 2.1"

# Server
gem "puma", ">= 5.0"

# Hotwire / JS
gem "importmap-rails"
gem "turbo-rails"
gem "stimulus-rails"

# JSON
gem "jbuilder"

# Background + cache (Rails 8 defaults)
gem "solid_cache"
gem "solid_queue"
gem "solid_cable"

# Boot speed
gem "bootsnap", require: false

# Deploy
gem "kamal", require: false
gem "thruster", require: false

# Forms
gem "simple_form"

# Windows timezone
gem "tzinfo-data", platforms: %i[ windows jruby ]

########################################
# Development + Test
########################################

group :development, :test do
  gem "debug", platforms: %i[mri windows], require: "debug/prelude"

  gem "bundler-audit", require: false
  gem "brakeman", require: false
  gem "rubocop-rails-omakase", require: false

  # ✅ RSpec Rails (IMPORTANT)
  gem "rspec-rails"

  # Needed for Le Wagon controller specs
  gem "rails-controller-testing"
end

########################################
# Development only
########################################

group :development do
  gem "web-console"
end

########################################
# Test only
########################################

group :test do
  gem "capybara"
  gem "selenium-webdriver"
end
