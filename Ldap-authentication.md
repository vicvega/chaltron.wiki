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

Now you can search and allow single user to authenticate through `Administration/Users` menu

To allow all LDAP users authentication without further abilitation, set `ldap_allow_all = true` in `config\initializers\chaltron.rb`, where you can also set roles for LDAP users

```ruby
# If ldap enabled (see config/initializers/devise.rb), set this to true to
# allow every ldap authenitcated users to access you application
config.ldap_allow_all = true

# Default roles granted to new users (if automatically created)
config.default_roles = [ role1, role2 ]
```