# Datatables

### Client side processing
See https://github.com/rweng/jquery-datatables-rails to know all details, but be aware that `chaltron` includes

 - all datatable assets (javascript and stylesheets) 
 - a javascript that triggers `dataTable` (with [default options](https://github.com/vicvega/chaltron/blob/master/app/assets/javascripts/chaltron/datatables.js.coffee#L3)) on each `table` with class `datatable` 

### Server side processing
See https://github.com/antillas21/ajax-datatables-rails and be aware that adding a `remote=true` property to a `$(table.datatable)` element triggers `dataTable` with server side options

**Remember to specify your database adapter in `config/initializers/ajax_datatables_rails.rb`**, for instance:

```ruby
AjaxDatatablesRails.configure do |config|
  # available options for db_adapter are: :pg, :mysql2, :sqlite3
  config.db_adapter = :mysql2

  # available options for paginator are: :simple_paginator, :kaminari, :will_paginate
  # config.paginator = :simple_paginator
end

```



