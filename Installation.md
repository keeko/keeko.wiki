Keep in mind, this is just to get the development version running.

## Download
To install keeko, use composer to create the keeko plattform project:

```
composer create-project 'keeko/keeko' <directory>
```

## Configuration

Rename `config/database.yaml.dist` to `config/database.yaml`, edit the file and enter your database connection parameters.

## Prepare Installation

### 1. Server Paths
Reserve a location in your server to the `public/` folder (e.g. `http://localhost/keeko/public/`).

### 2. Make folders writeable
The files folder must be writeable (Normally: `public/files/`).

### 3. Add your own packages
Modify `composer.json` and add additional packages you want to install

### 4. Create install code
Modify `public/install.php` and place the code to install your packages you added in step 2

### 5. Run the installation
Open install.php in your browser (e.g. `http://localhost/keeko/public/install.php`).

Which should create the api and the developer application, which are now accessable at `http://localhost/keeko/public/pi/` and `http://localhost/keeko/public/developer/`.