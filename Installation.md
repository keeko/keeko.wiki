Keep in mind, this is just to get the development version running.

## Prepare your System

### 1. Setup Environment

Install global packages:

```
composer global require fxp/composer-asset-plugin
```

Optionally install these global packages:

```
composer global require puli/cli:^1.0
```

## Download
To install keeko, use composer to create the keeko plattform project:

```
composer create-project --no-dev 'keeko/keeko' <directory>
```

During download you are probably asked to auth via github. That is, because in order to download assets a lot of requests are fired onto github. Too much for non-authorized requests. [More](https://github.com/fxpio/composer-asset-plugin/blob/master/Resources/doc/faqs.md#why-should-i-create-a-token-for-github).

## Configuration

Rename `config/database.yaml.dist` to `config/database.yaml`, edit the file and enter your database connection parameters.

## Installation

### 1. Server Paths
Reserve a location in your server to the `public/` folder (e.g. `http://localhost/keeko/`).

### 2. Make folders writeable
The files folder must be writeable (Normally: `res/files/`).

### 3. Add your own packages
Modify `composer.json` and add additional packages you want to install. Run `composer update --no-dev`.

### 4. Create install code
Modify `public/install.php` and place the code to install your packages you added in step 2

### 5. Run the installation
Open install.php in your browser (e.g. `http://localhost/keeko/install.php`).

Which should create the api and the developer application, which are now accessable at `http://localhost/keeko/api/` and `http://localhost/keeko/developer/`.

### 6. Cleanup

Remove the `public/install.php` so nobody will overwrite your installation.