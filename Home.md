## Building the image

After installing dependencies and downloading Omeka, we need to change a few key files, namely:
- Apache vhost config file (`omeka.conf`)
- Apache `.htaccess` file
- Database config file (`db.ini`)
- Omeka core config file (`config.ini`)

The Dockerfile adds in our custom versions of these files, and `run.sh` populates them with environment variables. Finally, `run.sh` starts apache with the `-D FOREGROUND` option to keep the container running.

### Environment variables

These variables can be hard-coded in the Dockerfile or specified when running `docker build`.

- `APPLICATION_ENV`: application environment used for Omeka logging, default `development`
- `OMEKA_DB_HOST`: location of the mysql database Omeka needs; default `localhost`
- `OMEKA_DB_USER`: user that will operate the mysql database, default `omeka`
- `OMEKA_DB_PASSWORD`: password of the above user, default `omeka`
- `OMEKA_DB_NAME`: name of the mysql database, default `omeka`
- `OMEKA_DB_PREFIX`: prefix of the mysql database, default `_omeka`
- `OMEKA_DB_CHARSET`: character set of the mysql database, default `utf8`
- `PHP_UPLOAD_MAX_FILESIZE`: max size of uploaded files in `php.ini`, default `10M`
- `PHP_POST_MAX_SIZE`: max size of files accepted by POST in `php.ini`, default `10M`

### `omeka.conf`

Docker will add the contents of the file as `/etc/apache2/sites-available/omeka.conf` in the container. It then enables `mod_rewrite`, disables the default welcome page, and enables Omeka using the conf file.

### `.htaccess` and `config.ini`

Docker will copy over the contents of the default Omeka `.htaccess` and `config.ini` files. If `APPLICATION_ENV` is not specified, Docker will default to `development` and `run.sh` will add the line
```
SetEnv APPLICATION_ENV development
```
to `.htaccess`, enabling detailed on-screen error reporting. It will also add the line
```
log.errors = true
```
to `config.ini`, enabling Omeka error logging in `/var/www/Omeka/application/logs/errors.log`.

### `db.ini` and `php.ini`

`run.sh` will use the `OMEKA_DB_` and `PHP_` environment variables above to populate these files.


