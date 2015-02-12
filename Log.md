# Log

`chaltron` provides a simple way to keep log messages in the database, by a simple `log` [model](https://github.com/vicvega/chaltron/blob/master/app/models/log.rb), with three attributes:

 * `message`
 * `category`
 * `severity`, included in `%w( info debug error )`

In your own controller you can generate log messages using

```ruby
info('message here', 'category here')  # generate an info message
debug('message here', 'category here')  # generate a debug message
error('message here', 'category here')  # generate an error message
```

You can also define a default category for all logs in a controller, as follows

```ruby
class GoodOldController < ApplicationController
  default_log_category :super_duper

  def do_something
    debug('Doing something')  # generate a debug message with category :super_duper
  end
end
```
Remember also to localize your own category in a `locale` file under `chaltron.logs.category`, as done [here](https://github.com/vicvega/chaltron/blob/master/config/locales/en.yml#L32)

### Permission
Using [cancancan](https://github.com/CanCanCommunity/cancancan/) you can set permission to access logs, modifying `app/models/ability.rb` as follows

```ruby
class Ability
  include CanCan::Ability

  def initialize(user)
   
    # See the wiki for details:
    # https://github.com/CanCanCommunity/cancancan/wiki/Defining-Abilities
    
    ...

    if user.is?(:duper_user)
      # user with role :duper_user can read just logs in 'super_duper' category
      can :read, Log, category: 'super_duper' 
    end
    
  end
end

```

### Syslog
You can have a copy of all log messages in `syslog`. Look in `config/initializers/chaltron.rb`

```ruby
  # If syslog enabled, all Log records will be available also in syslog flow
  # config.enable_syslog = false
  # config.syslog_facility = Syslog::LOG_SYSLOG
``` 