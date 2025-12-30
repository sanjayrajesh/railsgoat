# frozen_string_literal: true
source "https://rubygems.org"

#don't upgrade
gem "rails", '~> 8.1.1'

ruby "2.6.5"

gem "aruba"
gem "bcrypt"
gem "coffee-rails"
gem "execjs"
gem "foreman"
gem "jquery-fileupload-rails"
gem "jquery-rails", '~> 4.6.1'
gem "minitest"
gem "powder" # Pow related gem
gem "pry-rails" # not in dev group in case running via prod/staging @ a training
gem "puma", '~> 7.1.0'
gem "rails-perftest"
gem "rake"
gem "responders" #For Rails 4.2 # LOCKED DOWN, '~> 3.2.0'
gem "ruby-prof"
gem "sassc-rails"
gem "simplecov", require: false, group: :test
gem "sqlite3"
gem "therubyracer"
gem "turbolinks"
gem "uglifier"
gem "unicorn"

# Add SMTP server support using MailCatcher
# NOTE: https://github.com/sj26/mailcatcher#bundler
# gem 'mailcatcher'

group :development, :mysql do
gem "better_errors", '~> 2.10.1'
  gem "binding_of_caller"
  gem "bundler-audit"
  gem "guard-livereload"
  gem "guard-rspec"
  gem "guard-shell"
  gem "pry"
  gem "rack-livereload"
  gem "rb-fsevent"
  gem "rubocop-github"
  gem "travis-lint"
end

group :development, :test, :mysql do
gem "capybara", '~> 3.40.0'
  gem "database_cleaner"
gem "launchy", '~> 3.1.1'
  gem "poltergeist"
gem "rspec-rails", '~> 8.0.2'
  gem "test-unit"
end

group :openshift do
  gem "pg"
end

group :mysql do
  gem "mysql2"
end

gem 'activerecord', '~> 8.1.1'

gem 'activesupport', '~> 8.1.1'

gem 'actionpack', '~> 8.1.1'

gem 'actioncable', '~> 8.1.1'

gem 'addressable', '~> 2.8.8'

gem 'actionview', '~> 8.1.1'

gem 'sprockets-rails', '~> 3.5.2'

gem 'actionmailer', '~> 8.1.1'

gem 'actiontext', '~> 8.1.1'

gem 'sprockets', '~> 4.2.2'

gem 'globalid', '~> 1.3.0'

gem 'nokogiri', '~> 1.19.0'

gem 'rails-dom-testing', '~> 2.3.0'

gem 'actionmailbox', '~> 8.1.1'

gem 'rails-html-sanitizer', '~> 1.6.2'

gem 'loofah', '~> 2.25.0'

gem 'railties', '~> 8.1.1'

gem 'activemodel', '~> 8.1.1'

gem 'activejob', '~> 8.1.1'

gem 'activestorage', '~> 8.1.1'

gem 'rack', '~> 3.2.4'

gem 'rack-test', '~> 2.2.0'

gem 'tzinfo', '~> 2.0.6'
