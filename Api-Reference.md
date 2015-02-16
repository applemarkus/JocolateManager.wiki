# Documentation

Everything in [ ] is encrypted. Everything in ( ) not.

## Login/Logout/Register

To access the API, you have to login:  
     /api/login/?email=[email]&pwd=[password]

Register:  
    /api/register/?email=[email]&pwd=[password]

And you can even logout:  
    /api/logout

## Incoming Bill

Store bill in database  
    /api/incomingBill/?email=[email]&pwd=[password]&bill=[bill]

Get bills  
    /api/bills/?email=[email]&pwd=[password]

Get specific bill as html  
    /api/bill/?email=[email]&pwd=[password]&id=(bill_id)

## Packages (Delivery Status)

Get packages  
    /api/packages/?email=[email]&pwd=[password]

Get specific package  
    /api/package/?email=[email]&pwd=[password]&id=(package_id)