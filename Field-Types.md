There's a number of field types. Each one has a field parameters column, where you can customise the field  add in validation, add in a tooltip etc.:

### text

    {
        "tooltip":"",
        "max_number":1
    }

### upload

    {
        "validation": {
          "mimes":"gif,jpeg,bmp,png",
          "size":"5120"
        },
        "tooltip": "",
        "count": 1
    }

### checkbox

    {
        "values": {
          "checked": "1",
          "unchecked": "0"
        },
        "tooltip": ""
    }

### static
for printing static fields

### textarea
Textarea boxes


### dropdown (todo)

    {
        "validation": {
          "mimes":"gif,jpeg,bmp,png",
          "size":"5120"
        },
        "tooltip": "",
        "count": 1
    }

###datepicker
uses plugin here: http://eternicode.github.io/bootstrap-datepicker/ - as such, options can go into the options object like this..

    {
        "options":{
            "data-date-format": "dd/mm/yyyy",
            "data-date-today-button": "true"
        },
        "max_number":1,
        "tooltip": ""
    }

###tinymce

This shows a tinymce editor so they can add in links, images etc as content. It's based off the tinymce plugin. Advanced options will eventually be in here too.


### table
will be tabulated data for multiple fields