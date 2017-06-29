Here is how to extend `chaltron` to include other `oauth` authentication strategies (just like `twitter`, `facebook`... see [here](https://github.com/omniauth/omniauth/wiki/list-of-strategies) a list of strategies) using `devise` and `omniauth`

Start from a brand new `chatron` application.

Add the gem providing the strategy you want to use (I'm using [`omniauth-gitlab`](https://github.com/linchus/omniauth-gitlab) here)

```ruby
gem 'omniauth-gitlab'
```

and install it

```ruby
bundle
```

You need to configure it in an initializers script (`config/initializers/omniauth.rb`, for example)

```ruby
Devise.setup do |config|
  config.omniauth :gitlab,
    'YOUR_APPLICATION_ID',
    'YOUR_SECRET',
     # if you need other options, see https://github.com/linchus/omniauth-gitlab/blob/master/README.md#installation 
     # client_options: {
     #   site: 'https://gitlab.YOURDOMAIN.com',
     #   authorize_url: '/oauth/authorize',
     #   token_url: '/oauth/token'
     # }    
end

``` 

This will automatically generate a couple of new routes
```ruby
$ rails routes
...
  user_gitlab_omniauth_authorize GET|POST /users/auth/gitlab(.:format)          chaltron/omniauth_callbacks#passthru
  user_gitlab_omniauth_callback GET|POST /users/auth/gitlab/callback(.:format)  chaltron/omniauth_callbacks#gitlab
...
```

The first one (`/users/auth/gitlab`) will trigger a gitlab call for credentials.
The second one is the callback method you need to add in [`Chalton::OmniauthCallbacksController`](https://github.com/vicvega/chaltron/blob/master/app/controllers/chaltron/omniauth_callbacks_controller.rb)

