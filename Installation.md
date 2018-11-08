### 1. Requirements

Everything you need is a web-server with PHP 5.5 or later, composer and a MySQL-Database.

The following PHP extensions must be activated:

	session, exif, mbstring, gd, mysqli, json, zip, imagick

To use Lychee without restrictions, we recommend to increase the values of the following properties in `php.ini`:

```
max_execution_time = 200
post_max_size = 100M
upload_max_filesize = 20M
memory_limit = 256M
```

You might also take a look at [Issue #106](https://github.com/electerious/Lychee/issues/106) if you are using nginx or in the [FAQ](https://github.com/LycheeOrg/Lychee/wiki/FAQ#i-cant-upload-photos) if you are using CGI or FastCGI.

### 2. Download and install dependencies

The easiest way to download Lychee is with `git` and install php libraries with composer:

```
git clone --recurse-submodules https://github.com/LycheeOrg/Lychee.git
```

This will also download this Wiki and the source of [Lychee frontend](https://github.com/LycheeOrg/Lychee-front/).

### 3. Install PHP dependencies

First install [composer](https://getcomposer.org/) if not already available then do:
```
cd Lychee
composer update
```

### 4. Permissions

Change the permissions of `uploads/`, `data/` and all their subfolders. Sufficient read/write privileges are required.

```
chmod -R 775 uploads/ data/
```

### 5. Finish

Open Lychee in your browser and follow the given steps.

If you have trouble, take a look at the [FAQ](FAQ).
