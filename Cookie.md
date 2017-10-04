To initialise a Cookie object you can use the `new` statement, or you can create it with a JSON using the `createFromJSON` static function 
```
$cookieWithNew = new \Sqz\CookieHandler\Cookie( 
    string NAME , 
    string VALUE [, 
    int|DateTime EXPIRATION, 
    string PATH, 
    string DOMAIN, 
    bool HTTPS_ONLY, 
    bool HTTP_ONLY ] 
);


$cookieWithJson = \Sqz\CookieHandler\Cookie::createFromJSON({ 
    "name":"NAME", 
    "value":"VALUE", 
    "expire":"EXPIRATION", 
    "path":"PATH", 
    "domain":"DOMAIN", 
    "secure":"HTTPS_ONLY",
    "httpOnly":"HTTP_ONLY"
});
```
Only Name and Value are Mandatory. Default values for the other fields are:
- Expiration: 0 (session)
- Path: /
- Domain: null
- Secure: false
- HttpOnly: true

The Cookie class provides getters and setters for each field.