Keep in mind, this is just to get the development version running.

## Download
To install keeko, use composer to create the keeko plattform project:

```
composer create-project 'keeko/keeko' <directory> dev-master
```

Alternative: Check out your repository with your own plattform.

## Configuration

Copy `config/database.yml.dist` to `config/database.yml`, edit the file and enter your database connection parameters.

## Run Installation
Reserve a location in your server to the `public/` folder (e.g. `http://localhost/keeko/public/` in the simplest form). Open install.php in your browser (e.g. `http://localhost/keeko/public/install.php`). Which should create the api and the developer application, which are now accessable at `public/api/` and `public/developer/`.

## Your own installation
Modify composer.json and add your modules/apps to the require section. Modify `public/install.php` to run the installation for your own packages.