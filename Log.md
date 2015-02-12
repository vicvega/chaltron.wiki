# Log

`chaltron` provides a simple way to keep log messages in the database, by a simple `log` [model](https://github.com/vicvega/chaltron/blob/master/app/models/log.rb), with three attributes:

 * `message`
 * `category`
 * `severity` (one of `%w( info debug error )`)

In your own controller you can generate log messages using

```ruby
info('message here', 'category here')  # generate an info message
debug('message here', 'category here')  # generate a debug message
error('message here', 'category here')  # generate an error message
```

You can also define a default category for all logs in a controller, as follows

```ruby
class GoodOldController < ApplicationController
  default_log_category 'super duper'

  def do_something
    debug('Doing something')  # generate a debug message with category 'super duper'
  end
end
```