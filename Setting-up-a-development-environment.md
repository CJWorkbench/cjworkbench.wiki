To set up a development environment:

- Requires Python 3.5 or greater. We recommend [Anaconda](https://www.continuum.io/downloads).
- Install [npm](https://www.npmjs.com/)
- git clone this repo `git clone https://github.com/jstray/cjworkbench.git`
- `pip install -r requirements.txt` to install Python packages
- `pip install -r requirements-dev.txt` to install packages required for development
- `npm install` to install JavaScript packages
- `npm install -g` to install JavaScript packages globally
- `python manage.py migrate sites` to initialize the database
- `python manage.py migrate` to initialize more of the database
- `python manage.py createsuperuser` or you won't be able to login


To run:
- `python manage.py runserver` to start the Django server. It will automatically recompile any .py file you edit.
- The first time you run, or when modules have changed, browse to `127.0.0.1:8000/api/initmodules` to load module definitions (needed on first run, or when modules changed)

Go to `127.0.0.1:8000` to list available workflows.

To develop:
- `./watchjs` to compile JS and CSS whenever changed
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
