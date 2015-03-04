To enable LDAP authentication, modify `config/initailizers/devise.rb` as described [here](https://github.com/rkesters/gitlab_omniauth-ldap).

An example follows
```ruby
Devise.setup do |config|
  config.omniauth :ldap,
      host:     '10.101.10.1','directory.services.external.local',
      base:     'dc=intridea, dc=com',
      uid:      'sAMAccountName',
      port:     636,
      method:   :ssl
      bind_dn:  'default_bind_dn', 
      password: 'password',
      name_proc: Proc.new {|name| name.gsub(/@.*$/,'')}
end
```