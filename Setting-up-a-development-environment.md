## Initial setup
Requires Python 3.6. We recommend [Anaconda](https://www.continuum.io/downloads).

- Install [npm](https://www.npmjs.com/)
- `git clone https://github.com/CJWorkbench/cjworkbench.git` to clone this repo
- `pip install pipenv` for [pipenv](https://docs.pipenv.org/) 
- `pipenv sync --dev` to install Python packages
- `npm install` to install JavaScript packages
- `bin/dev` to run database migrations, create the superuser (email `admin@localhost` password `admin123`), start compiling JavaScript/CSS files, and run Django
- Browse to http://localhost:8000 and log in as `admin@localhost` / `admin123`
- You will be prompted to confirm your email. In a separate terminal, `cat local_mail/*.log` and visit the confirmation URL therein.

## Running the server

- `bin/dev` to run pending migrations, start compiling JavaScript/CSS files, and run Django
- Browse to http://localhost:8000

If you test features that send email (such as confirmation email for new accounts) the email will appear in the `local_mail` folder in your `cjworkbench` directory.

## Running tests

### Backend
`pipenv run ./manage.py test` 

### Front end
`npm test`

### All tests including integation tests

Install [Docker](https://docs.docker.com/install/) and [geckodriver](https://github.com/mozilla/geckodriver/releases) and then run `./bin/integration-test` for integration tests.

Geckodriver isn't obvious to install. On a Mac, do
```
wget https://github.com/mozilla/geckodriver/releases/download/v0.20.1/geckodriver-v0.20.1-macos.tar.gz
tar -xzf geckodriver-v0.20.1-macos.tar.gz
chmod +x geckodriver
sudo mv geckodriver /usr/local/bin
```

Then run `bin/integration-test`

This builds (if necessary) and runs a production Docker container. This also executes back and end front end tests. Then this container is started and used as the server for integration tests.  

To run just one test integration test:

```
bin/integration-test integrationtests.lessons.test_load_public_data
```

If any test fails, the Docker process keeps running (you can see it with `docker ps`) and you can re-run any specific test without rebuilding/restarting the container like this,

```
pipenv run python -m unittest -v integrationtests.lessons.test_load_public_data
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
Once you've created this file run `pipenv run ./manage.py load_socialaccounts`

## To develop certain features

### GoogleConnect.js

To download from Google Drive:

1. Browse to https://console.developers.google.com
1. Create a new organization, if wanted
1. Create a new project within that organization: `Workbench Dev`
1. Enable the `Google Drive` API
1. Enable the `Google Picker` API
1. Add credentials for `Google Drive API` for a `Web server` accessing `User data`: Name `GoogleConnect`, authorized origin `http://localhost:8000`, authorized redirect URI `http://localhost:8000/oauth`, product name `Workbench Dev`.
1. Download `client_id.json` or `client_secret_XXXXX.json` (they're the same)
1. Move that file into your Workbench project directory, as `client_secret.json`. (It's in `.gitignore`: Google terms dictate it stay private.)
1. Restart `bin/dev`
1. Create a new workflow and add a `Google Drive` module.
1. Sign in.
1. Pick a file.
1. Click `Update`

### TwitterConnect.js

To let users authenticate with Twitter:

1. Browse to https://apps.twitter.com
1. Click `Create New App`. Call it `Workbench Dev [random numbers]`, description `Authenticator for CJWorkbench Twitter module, in dev mode only`, website `http://example.org`, callback URL `http://localhost:8000/oauth`. Read and agree to the developer agreement. Click `Create your Twitter application`.
1. Browse to `Permissions`. Switch to `Read only` and click `Update Settings`.
1. Browse to `Keys and Access Tokens`. Copy/paste these into a new file called `twitter_secret.json` in the root of the project (we `.gitignore` it, because Twitter asks us to keep it private) with contents `{"key":"....","secret":".....","redirect_url":"http://localhost:8000/oauth"}`.
1. Restart `bin/dev`
1. Create a new workflow and add a `Twitter` module.
1. Sign in.
1. Pick a search.
1. Click `Update`