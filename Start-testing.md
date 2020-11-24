1. up selenium containe:

`docker-compose up -d`

2. run topic test

`docker-compose exec app php artisan dusk tests/Browser/Topic`

3. run topic test

`docker-compose exec app php artisan dusk tests/Browser/Response`

Obs:

* If you want to go to see the tests run, you must have Remmina installed

* to view the tests, in the terminal open remmina

* vpn: localhost:5901 or 5900 , password: secret

* then finally at the terminal to run the tests

`docker-compose exec -e LAUNCH_BROWSER=true app php artisan dusk tests/Browser/Topic`

`docker-compose exec -e LAUNCH_BROWSER=true app php artisan dusk tests/Browser/Response`