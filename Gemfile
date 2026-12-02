# frozen_string_literal: true

source 'https://rubygems.org'

# Reduces boot times through caching; required in config/boot.rb
gem 'bootsnap', require: false
gem 'bootstrap-datepicker-rails'
gem 'bootstrap-sass'
gem 'concurrent-ruby', '<= 1.3.7' # see https://github.com/rails/rails/issues/54271
gem 'csv'
gem 'drb'
gem 'exception_notification'
gem 'faraday' # used for Sequencescape health check
gem 'hashie'
gem 'jquery-rails'
gem 'json', '< 3.2' # json 3.2.0 breaks Sprockets::Manifest (create_additions keyword)
gem 'json_api_client'
gem 'mutex_m'
gem 'oj', '~> 3.13'
gem 'ostruct'
gem 'pmb-client', '0.1.0', github: 'sanger/pmb-client'
gem 'puma'
gem 'rails', '~> 8.1.4', '>= 7.0.8.7'
gem 'roo', '~> 2.8.0'
gem 'sanger_barcode_format', github: 'sanger/sanger_barcode_format', branch: 'development'
gem 'sassc-rails'
gem 'sprint_client'
gem 'syslog'

group :development do
  gem 'listen'
  gem 'pry-rails'
  gem 'uglifier', '>= 1.3.0'
  gem 'yard', require: false
end

group :test, :development do
end

group :lint do
  gem 'rubocop', require: false
  gem 'rubocop-rails', require: false
end

group :test do
  gem 'capybara'
  gem 'capybara-selenium'
  gem 'launchy'
  gem 'minitest'
  gem 'minitest-rails'
  gem 'minitest-rails-capybara'
  gem 'mocha'
  gem 'rails-controller-testing'
  gem 'rspec-rails'
  gem 'selenium-webdriver', '~> 4.1', require: false
  gem 'simplecov', require: false
  gem 'simplecov-lcov', require: false
  gem 'timecop'
end
