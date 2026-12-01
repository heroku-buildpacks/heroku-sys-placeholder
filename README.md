# heroku-sys/placeholder

This package reserves the `heroku-sys` vendor name on Packagist. Don't install it.

The Heroku PHP buildpacks install PHP, extensions, web servers and Composer itself as Composer packages from their own platform repository. Those packages use the `heroku-sys/` prefix, so their names never collide with packages on Packagist.

For more information, see the buildpacks:

- [heroku/heroku-buildpack-php](https://github.com/heroku/heroku-buildpack-php)
- [heroku/buildpacks-php](https://github.com/heroku/buildpacks-php)
