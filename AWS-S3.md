[Fog AWS](https://github.com/fog/fog-aws) is used to for Amazon S3 support, but requires an additional gem. Add the following to your Gemfile:

```
gem "fog-aws"
```

In your projects, create a file at `config/initializers/carrierwave.rb` and add the following:

```
CarrierWave.configure do |config|
  config.storage = :fog

  config.fog_directory  = ENV["S3_BUCKET"]

  config.fog_credentials = {
    provider: "AWS",
    aws_access_key_id: ENV["S3_KEY"],
    aws_secret_access_key: ENV["S3_SECRET"]
  }

  config.cache_dir = "#{Rails.root}/tmp/uploads" # For Heroku
end
```

Additional Fog providers, including Rackspace, Dropbox, Azure and Google, can be [found on Github](https://github.com/fog).
