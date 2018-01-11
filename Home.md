Welcome to the jwt-auth wiki!

How install..

by composer run the command.

 `composer require dinho19sp/jwt-auth`

step 2.

in the file config/config.php add:

` 'providers' => [...

       D19sp\JWTAuth\Providers\JWTAuthServiceProvider::class,
]`

step 3.

in the same file add in the line:

`'aliases' => [...

         'JWTAuth'   => D19sp\JWTAuth\Facades\JWTAuth::class,

         'JWTFactory' => D19sp\JWTAuth\Facades\JWTFactory::class
]`

step 4.

Publish the Provider, run this code:

> php artisan vendor:publish --provider="D19sp\JWTAuth\Providers\JWTAuthServiceProvider"

and after of published of the Provider:
run the command for create the secret key for jwt.

> php artisan jwt:generate

if go succes, it's show the message `jwt-auth secret [lhndkfbbhBthrtPkV5zBr0A5OoqWJQb] set successfully.
`
for more information go this [ site](https://rafaell-lycan.com/2016/construindo-restful-api-laravel-parte-3/)