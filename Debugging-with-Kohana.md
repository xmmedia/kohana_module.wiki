Here are a bunch of methods to make debugging in PHP easier:

```php
<?php
// to echo to the page/screen
echo Debug::vars($var);
<?php echo Debug::vars($var); ?>

<?php
// logs a string to a the default log file
// all of the following will include the "DEBUG" prefix
Kohana::$log->add(Kohana_Log::DEBUG, '')->write();

// logs $var to the default log file
Kohana::$log->add(Kohana_Log::DEBUG, $var)->write();

// logs the last query as a string to the default log file
Kohana::$log->add(Kohana_Log::DEBUG, Database::instance()->last_query)->write();

// logs a query as a string to the default log file (compiles the db query)
Kohana::$log->add(Kohana_Log::DEBUG, $query->compile(Database::instance()))->write();

// logs the K Debug of $var to the default log file
Kohana::$log->add(Kohana_Log::DEBUG, Debug::vars($var))->write();

// logs the print_r() of $var to the default log file
Kohana::$log->add(Kohana_Log::DEBUG, print_r($var, TRUE))->write();

// logs the print_r() of $_POST to the default log file
Kohana::$log->add(Kohana_Log::DEBUG, print_r($_POST, TRUE))->write();

// logs the peak memory usage in bytes to the default log file
Kohana::$log->add(Kohana_Log::DEBUG, Text::bytes(memory_get_peak_usage()))->write();

// logs the exception ($e) message to the default log file
Kohana::$log->add(Kohana_Log::DEBUG, $e->getMessage())->write();
```

## JS
```javascript
// logs object to the console
// makes sure that it doesn't get update each time the var changes
console.log(JSON.parse(JSON.stringify(myObject)));
```