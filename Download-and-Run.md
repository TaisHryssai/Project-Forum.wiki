1. Requirements
* Docker
* Docker Compose
2. Create a new folder and access it:

 `mkdir workspace`

 `cd workspace`

3. Clone the project

`git clone https://github.com/TaisHryssai/Project-Forum.git`

4. Access the project folder

`cd Project-Forum`

5. To assemble the directories needed for your Laravel project and avoid the overhead of installing Composer globally:

`docker run --rm -v $(pwd):/app composer install`

6. To define permissions on the project directory so that it belongs to your user:

`sudo chown -R $USER:$USER ~/Project-Forum`

7.Make a copy of the .env.example file that Laravel includes by default and then rename the copy to .env, which is the file that Laravel hopes to define its environment:

`cp .env.example .env`

8.In the .env file, change some data related to the database:

`DB_CONNECTION=mysql`

`DB_HOST=db`

`DB_PORT=3306`

`DB_DATABASE=forum`

`DB_USERNAME=forum`

`DB_PASSWORD=forum`

9. Build the app container

`docker-compose build --build-arg USER_ID=$(id -u) --build-arg GROUP_ID=$(id -g) app`

10. Issue a single command to start all containers, create the volumes, configure and connect the networks:

`docker-compose up -d`

11. Generate a key for the project:

`docker-compose exec app php artisan key:generate`

12. Cache these settings in a file, which will increase the application loading speed:

`docker-compose exec app php artisan config:cache`

13. To perform the table migrations to the database:

`docker-compose exec app php artisan migrate`

14. To install all packages and libraries:

`docker-compose exec app composer install`

15. To compile the project sass:

`docker-compose exec app npm install`

`docker-compose exec app npm run watch`

16. Access the application in your browser

http://localhost:81