Support Table Field: https://de.wordpress.org/plugins/advanced-custom-fields-table-field/

```javascript
$(document).on('acf_duplicate:table', function(e){
    var $src = $(e.target),
        $dest = e.destination;

    $dest.find('.acf-table-table').html( $src.find('.acf-table-table').html() );
    $dest.find('select').val( $src.find('select').val() ).trigger('change');

    e.preventDefault();
});
```
