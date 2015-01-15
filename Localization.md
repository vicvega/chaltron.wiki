Chaltron is localized in english (default) and italian

Simply set in `config/application.rb`
```ruby
config.i18n.default_locale = :it
```

### Javascript
All javascript used by `Chaltron` (e.g. `Datatables`) is localized by [this class](https://github.com/vicvega/chaltron/blob/master/app/assets/javascripts/chaltron/localization.js.coffee#L1)

Simply set in your javascript
```javascript 
Chaltron::lang = 'it'
```


