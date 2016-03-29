# Welcome to the pws-schedule wiki!

## Installation

clone the repository:

`git clone git@github.com:SibLiant/pws-schedule.git my_install_directory` 

install the necessary vendor files via composer:

`cd my_install_directory`

look for composer.json file and installs vendors

`composer install`

create a new environment config file and generate a new laravel app key

`touch .env; php artisan key:generate`