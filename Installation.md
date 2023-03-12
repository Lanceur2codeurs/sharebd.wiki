## Installation
git clone 

Dans votre projet :
composer install
cp .env .env.local

Configurer la base de données dans le .env.local
* php bin/console doctrine:database:create
* php bin/console make:migration
* php bin/console doctrine:migrations:migrate
* php bin/console doctrine:fixtures:load