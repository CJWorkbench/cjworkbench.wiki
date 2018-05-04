## Initial setup
Requires Python 3.5 or greater. We recommend [Anaconda](https://www.continuum.io/downloads).

- Install [npm](https://www.npmjs.com/)
- git clone this repo `git clone https://github.com/CJWorkbench/cjworkbench.git`
- `pip install -r requirements.txt` to install Python packages
- `pip install -r requirements-dev.txt` to install packages required for development
- `npm install` to install JavaScript packages
- `python manage.py migrate sites` to initialize the database
- `python manage.py migrate` for yet more initialization
- `python manage.py createsuperuser` or you won't be able to login
- `mkdir media` to initialize the uploaded files / cached data directory

Before running the first time: 

- `./watchjs` to compile JS and CSS whenever changed. Let it finish then quit.
- `python manage.py runserver` to start the Django server.
- browse to `127.0.0.1:8000/api/initmodules` to load module definitions (needed on first run, or when modules changed)


## Running the server

- `python manage.py runserver` to start the Django server. It will automatically recompile any .py file you edit.
- `./watchjs` to compile JS and CSS whenever changed.
- Go to `127.0.0.1:8000` to list available workflows.

If you test features that send email (such as confirmation email for new accounts) the email will appear in the `mail` folder in your `cjworkbench` directory.

## Running tests

- `python manage.py test` for back end tests
- `npm test` for front end tests
- `python manage.py test integrationtests` for integration tests. You will first need to install Firefox and [geckodriver](https://github.com/mozilla/geckodriver/releases)

Geckodriver isn't obvious to install. On a Mac, do
```
wget https://github.com/mozilla/geckodriver/releases/download/v0.19.1/geckodriver-v0.19.1-macos.tar.gz
tar -xzf geckodriver-v0.19.1-macos.tar.gz
chmod +x geckodriver
sudo mv geckodriver /usr/local/bin
```

## To test social account logins
If you want to test logging in with Facebook and Google, you'll need to either manually set up social applications in the Django admin interface, or get or create a file called `socialaccounts_secrets.json` in the project root. The file contains a list of objects defining a social account, like so:
```
{
    'name':'Display Name',
    'provider':'social_acccount_provider', // a full list is here: https://django-allauth.readthedocs.io/en/latest/providers.html
    'client_id':'12345', // Your chosen provider's app id/client id -- everyone calls this something different
    'secret':'12345' // Same as above but for client_secret
}
```
Once you've created this file run `python manage.py load_socialaccounts`


