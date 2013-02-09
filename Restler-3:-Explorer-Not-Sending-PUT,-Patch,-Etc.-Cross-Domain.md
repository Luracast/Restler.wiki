When Using Restler 3 for APIs that need to be supported cross domain.  You can place these items in the beginning of your php file to allow Cross Origin Requests.

    header('Access-Control-Allow-Origin: *');
    header('Access-Control-Allow-Methods: POST, GET, OPTIONS, PUT, PATCH, DELETE');
    header('Access-Control-Max-Age: 1000');
    if(array_key_exists('HTTP_ACCESS_CONTROL_REQUEST_HEADERS', $_SERVER)) {
        header('Access-Control-Allow-Headers: '
               . $_SERVER['HTTP_ACCESS_CONTROL_REQUEST_HEADERS']);
    } else {
        header('Access-Control-Allow-Headers: *');
    }

Allow Origin * allows any domain to request your api
    header('Access-Control-Allow-Origin: *');

Allow Methods Allows any of the listed methods to be sent to your api
    header('Access-Control-Allow-Methods: POST, GET, OPTIONS, PUT, PATCH, DELETE');

Max-Age: 1000: sets wither the browser Caches the Result So it always requests a new copy after 1000 seconds



