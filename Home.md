# Home

**TETHYS** - Data Publisher for Geoscience Austria is a digital data library and a data publisher for earth system science. Data can be georeferenced in time (date/time) and space (latitude, longitude, depth/height)

## Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes. See deployment for notes on how to deploy the project on a live system.

### Step1: install required system tools and programming languages

* [System Tools Installation (Ubuntu)](SystemToolsUbuntu)

### Step 2. install PostgreSQL database:

* [PostgreSQL Installation an database creation (Ubuntu)](PostgreSqlUbuntu)

### Step 3. install and configure Solr

* [Solr on Ubuntu](SolrUbuntu)

### Step 4. Download and Install Tethys:

Please check the official laravel installation guide for server requirements before you start. [Official Documentation](https://laravel.com/docs/6.x/installation#installation)

Create web folder:\
`sudo mkdir -p /var/www/tethys-app/`

Clone the repository to your web folder:\
`git clone git@github.com:geolba/tethys.git /var/www/tethys-app/`

Switch to the repo folder:\
`cd /var/www/tethys-app/`

Install all the dependencies using composer

    composer install --optimize-autoloader --no-dev

Copy the example env file and make the required configuration changes in the .env file

    cp .env.example .env

Generate a new application key

    php artisan key:generate

Run the database migrations (**Set the database connection in .env before migrating**)

    php artisan migrate

Grant folder permissions for webserver user

    sudo chgrp -R www-data storage bootstrap/cache
    sudo chmod -R ug+rwx storage bootstrap/cache

## Local Development

To develop locally, you must run a local web server.
To run:

`php artisan serve`

This will start the server on <http://localhost:8080> from the current working directory.
