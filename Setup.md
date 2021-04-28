# Project Setup
1. [Setup a composer project](https://getcomposer.org/doc/01-basic-usage.md).
2. We recommend using autoloading with the PSR-4 standard. To do this, add the following to your `composer.json`.
   ```json
      "autoload":{
        "psr-4":{
            "example\\ns\\":"src/"
        }
    },
   ```
   The above tells composer that everything in the `src` folder will be in the namespace `example\ns`. Change this to whatever you want. A good rule of thumb is to use a domain or organization name that the project is for. If it is a personal project `me\[project name]` is a good convention.

   Any files and folders inside of `src` will be appended to the namespace string automatically. Class, trait, and interface names should match their file names.
  - `src/controllers/Index.php` will be
    ```php
    <?php namespace example\ns\controllers; // 'controllers' is the NS because this file is in the 'controllers' folder.

    // We use PSR-4 too so composer knows that net\peacefulcraft\apirouter\controller\Controller
    // means the file located at src/controller/Controller.php will contain a class, trait,
    // or interface called 'Controller' inside our repo.
    use net\peacefulcraft\apirouter\controller\Controller;

    // Because we've declared to PHP that we will use Controller, we can reference it as just 'Controller' in this file.
    class Index implements Controller {...}
    
    ?>
    ```
3. Add this repo to your project's `composer.json` file:
   ```json
   "repositories": [
        {
            "type": "vcs",
            "url": "https://github.com/peacefulcraft-network/api-router"
        }
    ]
   ```
4. You will need to set your `minimium-stability` to `dev` in `composer.json` or else composer will not let you install from a VCS repo.
5. Run `composer require pcn/api-router`.

# Integrating the Framework
...