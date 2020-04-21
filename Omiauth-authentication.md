Here is how to extend `chaltron` to include other `oauth` authentication strategies (just like `twitter`, `facebook`... see [here](https://github.com/omniauth/omniauth/wiki/list-of-strategies) a list of strategies) using `devise` and `omniauth`

Start from a brand new `chaltron` application.

Add the gem providing the strategy you want to use (I'm using [`omniauth-gitlab`](https://github.com/linchus/omniauth-gitlab) here)

```ruby
gem 'omniauth-gitlab'
```

and install it

```
bundle
```

You need to configure it in an initializers script (`config/initializers/omniauth.rb`, for example)

```ruby
Devise.setup do |config|
  config.omniauth :gitlab,
    'YOUR_APPLICATION_ID',
    'YOUR_SECRET',
     # if you need other options, 
     # see https://github.com/linchus/omniauth-gitlab/blob/master/README.md#installation 
     # client_options: {
     #   site: 'https://gitlab.YOURDOMAIN.com',
     #   authorize_url: '/oauth/authorize',
     #   token_url: '/oauth/token'
     # }    
end

``` 

This will automatically generate a couple of new routes
```
$ rails routes
...
  user_gitlab_omniauth_authorize GET|POST /users/auth/gitlab(.:format)          chaltron/omniauth_callbacks#passthru
  user_gitlab_omniauth_callback GET|POST /users/auth/gitlab/callback(.:format)  chaltron/omniauth_callbacks#gitlab
...
```

The first one (`/users/auth/gitlab`) will trigger a gitlab call for credentials.
The second one is the callback method you need to add in [`Chalton::OmniauthCallbacksController`](https://github.com/vicvega/chaltron/blob/master/app/controllers/chaltron/omniauth_callbacks_controller.rb)


Here is a sample implementation (may be in the same `config/initializers/omniauth.rb` file)

```ruby
Rails.application.config.to_prepare do
  Chaltron::OmniauthCallbacksController.class_eval do

    def gitlab

      # here oauth contains all user information provided by gitlab
      # you may want to see what is included
      # puts '##########################################'
      # puts oauth.inspect
      # puts '##########################################'
      
      # 
      # search for a User already signed in with provider gitlab and the same uid
      # note that extern_uid is unique in the scope of provider
      #
      user = ::User.where(provider: oauth.provider, extern_uid: oauth.uid).last

      #
      # Here you may want to identify a user already signed in with a different strategy.
      # In this case you may want to use email as unique key for users (even with different login strategies)
      #
      # see https://github.com/vicvega/chaltron/blob/master/lib/chaltron/ldap/user.rb#L48
      #
      if user.nil?
        user = ::User.find_by(email: oauth.info.email) 
        user.update_attributes!(extern_uid: oauth.uid, provider: oauth.provider) unless user.nil?
      end

      #
      # If first login, create a new user 
      #
      if user.nil?
        user = ::User.new(
          provider: oauth.provider,
          extern_uid: oauth.uid,
          username: oauth.info.username.to_s.force_encoding('utf-8'),
          fullname: oauth.info.name.to_s.force_encoding('utf-8'),
          email: oauth.info.email,
          password: Devise.friendly_token[0,20],
        )
        # you may want to assign default roles here
        # user.roles = ["role1", "role2"]
        user.save!
      end

      #
      # Log, login and go!
      #
      # use event option to trigger warden callback 
      sign_in_and_redirect(user, event: :authentication)
      set_flash_message(:notice, :success, kind: 'gitlab')
    end
  end
end
```

Now you may want to modify the [deafult `chaltron` login view](https://github.com/vicvega/chaltron/blob/master/app/views/devise/sessions/new.html.erb), creating a `app/views/devise/sessions/new.html.erb` file
```erb
<div class='container login-box'>
  <div class='panel panel-primary'>
    <div class='panel-heading'><h4><%= t '.title' %></h4></div>
    <div class='panel-body'>

      <% if ldap_enabled? %>
        <div class='col-sm-offset-3 col-sm-9'>
          <ul class='nav nav-tabs' role='tablist'>
            <li class='active'>
              <%= link_to 'LDAP', '#tab-ldap', data: {toggle: 'tab'} %>
            </li>
            <li>
              <%= link_to 'Standard', '#tab-local', data: {toggle: 'tab'} %>
            </li>
          </ul>
        </div>
        <div class='tab-content'>
          <div id='tab-ldap' class='tab-pane active'>
            <%= render partial: 'devise/sessions/new_ldap' %>
          </div>
          <div id='tab-local' class='tab-pane'>
            <%= render partial: 'devise/sessions/new_local' %>
          </div>
        </div>
      <% else %>
        <!-- LDAP not enabled -->
        <%= render partial: 'devise/sessions/new_local' %>
      <% end %>
      <hr>
      <%= render partial: 'devise/sessions/omniauth_box' %>
    </div>
  </div>
</div>

```

Which is the same as the [default](https://github.com/vicvega/chaltron/blob/master/app/views/devise/sessions/new.html.erb) with a couple of lines more     
```erb
 <hr>
 <%= render partial: 'devise/sessions/omniauth_box' %>
```

And create the partial `app/views/devise/sessions/_omniauth_box.html.erb`

```erb
Sign in with
<%= link_to user_gitlab_omniauth_authorize_path do %>
  <%= image_tag 'gitlab.png', class: 'omniauth-image' %>
<% end %>
```

Just add a bit of stylesheets (`app/assets/stylesheets/omniauth.scss`)
```scss
.omniauth-image {
  margin-left: 10px;
  height: 32px;
  width: 32px;
}
```

and get your favorite `gitlab.png` [here](https://about.gitlab.com/press/).

Enjoy!