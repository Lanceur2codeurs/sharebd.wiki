## Installation sur le nuage pédagogique
git clone git@github.com:Lanceur2codeurs/sharebd.git

Dans votre projet :
* composer install
* cp .env .env.local
* Configurer la base de données dans le .env.local

Puis
* php bin/console doctrine:database:create
* php bin/console make:migration
* php bin/console doctrine:migrations:migrate
* php bin/console doctrine:fixtures:load