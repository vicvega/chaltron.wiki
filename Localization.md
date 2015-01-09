Chaltron is localized in english (default) and italian

Simply set in `config/application.rb`
```ruby
config.i18n.default_locale = :it
```
### Datatables
Datatables are initialized [here](https://github.com/vicvega/chaltron/blob/master/app/assets/javascripts/chaltron/main.js.coffee#L7)

To modify locale on an already initiallized datatable you have to retrieve, destroy and re-initialize, adding the following coffescript to your application
```coffeescript
$(document).on 'page:change', ->
  $('.datatable').DataTable({
    destroy: true,
    autoWidth: false,
    responsive: true,
    language: {
      sEmptyTable:     "Nessun dato presente nella tabella",
      sInfo:           "Vista da _START_ a _END_ di _TOTAL_ elementi",
      sInfoEmpty:      "Vista da 0 a 0 di 0 elementi",
      sInfoFiltered:   "(filtrati da _MAX_ elementi totali)",
      sInfoPostFix:    "",
      sInfoThousands:  ",",
      sLengthMenu:     "Visualizza _MENU_ elementi",
      sLoadingRecords: "Caricamento...",
      sProcessing:     "Elaborazione...",
      sSearch:         "Cerca:",
      sZeroRecords:    "La ricerca non ha portato alcun risultato.",
      oPaginate: {
          sFirst:      "Inizio",
          sPrevious:   "Precedente",
          sNext:       "Successivo",
          sLast:       "Fine"
      },
      oAria: {
          sSortAscending:  ": attiva per ordinare la colonna in ordine crescente",
          sSortDescending: ": attiva per ordinare la colonna in ordine decrescente"
      }
    }
  });  
```