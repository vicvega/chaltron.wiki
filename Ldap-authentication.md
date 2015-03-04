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

To allow all LDAP users authentication without further abilitation, set `ldap_allow_all = true` in `config\initializers\chaltron.rb`

```
Chaltron.setup do |config|
  # Add new roles to the right and NEVER change role order, or you'll break every role bitmask
  # config.roles = %w( admin user_admin )

  # If ldap enabled (see config/initializers/devise.rb), set this to true to
  # allow every ldap authenitcated users to access you application
  config.ldap_allow_all = true

  # Default roles granted to new users (if automatically created)
  # config.default_roles = []

  # If syslog enabled, all Log records will be available also in syslog flow
  # config.enable_syslog = false
  # config.syslog_facility = Syslog::LOG_SYSLOG
end
```