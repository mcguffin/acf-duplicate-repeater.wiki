Support {your_field}: {your_field_plugin_url}

```javascript
$(document).on('acf_duplicate:{your_field_type}', function(e){
    var $src = $(e.target),
        $dest = e.destination;

    // get all values from $src ...

    // ... and update them in $dest

    e.preventDefault();
});
```
