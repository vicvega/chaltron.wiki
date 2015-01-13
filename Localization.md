Chaltron is localized in english (default) and italian

Simply set in `config/application.rb`
```ruby
config.i18n.default_locale = :it
```

### Datatables
Datatables are initialized using a class, which use localization based on a [class variable](https://github.com/vicvega/chaltron/blob/master/app/assets/javascripts/chaltron/datatables.js.coffee#L8)

Simply set in your javascript
```javascript 
DataTableBuilder::lang = 'it'
```


