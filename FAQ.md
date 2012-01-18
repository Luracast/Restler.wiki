A FAQ will be created here. Please give us some time to fill it.


If you have any questions in the meantime plesae go to the [Issues](https://github.com/Luracast/Restler/issues) part and ask your question.

***

Q. Can i create different custom routes to 1 function.

A. Yes you can. Here is an example:

```php
<?php

class test {


  /**
  * @url GET /test
  * @url GET /another/test
  * @url DELETE /test
  */
  function customfunction() {

  }

}

?>
```


***

Q. What does CRUD mean?

A. 
```php
CRUD stands for Create Read Update Delete.

You can map this to HTTP verbs as: Post Get Put Delete.

These HTTP verbs are used in the HTTP requests.

```

***

Q. How do i execute a DELETE command.

A.
```php
You will need to give the identifier in the url instead of in the body.

For example: 
DELETE http://help.luracast.com/restler/examples/_006_crud/index.php/author/2
or
DELETE http://help.luracast.com/restler/examples/_006_crud/index.php/author?id=2
```