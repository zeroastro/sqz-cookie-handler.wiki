You can initialise the Cookie Handler with or without an encryption key as parameter. 
To perform a data encryption it's mandatory to set up a key.

```
$cookieHandler = new \Sqz\CookieHandler\CookieHandler(); // Encryption disabled
$cookieHandlerSecure = new \Sqz\CookieHandler\CookieHandler(string ENCRYPTION_KEY); // Encryption enabled
```

Once the class has ben initialised, you can Save, Retrieve and Remove cookies.
Saving a cookie using the name of an existing cookie will overwrite it.

```
$cookieHandler->saveCookie(\Sqz\CookieHandler\Cookie COOKIE);
$cookie = $cookieHandler->getCookie(string COOKIE_NAME);
$cookieHandler->removeCookie(string COOKIE_NAME);
```

Encryption/Decryption are automatically used wheter or not a key has been set.