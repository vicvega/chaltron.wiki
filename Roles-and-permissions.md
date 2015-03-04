To provide authirization, `chaltron` uses [`cancancan`](https://github.com/CanCanCommunity/cancancan/) with two default roles (`admin` and `user_admin`).

To add new custom roles modify `config/initalizers/chaltron.rb`, as follows
```ruby
# Add new roles to the right and NEVER change role order, or you'll break every role bitmask
config.roles = %w( admin user_admin my_custom_role )
```
and don't forget localization
```yml
en:
  roles:
    my_custom_role: Some special role
``` 