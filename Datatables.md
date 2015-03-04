# Datatables

### Client side processing
See https://github.com/rweng/jquery-datatables-rails to know all details, but be aware that `chaltron` includes

 - all datatable assets (javascript and stylesheets) 
 - a javascript that triggers `dataTable` (with [default options](https://github.com/vicvega/chaltron/blob/master/app/assets/javascripts/chaltron/datatables.js.coffee#L3)) on each `table` with class `datatable` 
 - [Moment.js](http://momentjs.com/) to fix date sorting issue. See http://www.datatables.net/blog/2014-12-18

### Server side processing
See https://github.com/antillas21/ajax-datatables-rails and be aware that adding a `remote=true` property to a `$(table.datatable)` element triggers `dataTable` with server side options




