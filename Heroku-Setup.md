This project uses Heroku as its hosting provider. There are a few things needed to get this setup.

### Setup Heroku App

Create a new project in Heroku. Choose GitHub as the deployment method and connect to your GitHub repository (may need to grant GitHub permissions to Heroku). Choose automatic deployments on commit.

### Add Dependencies

Add these libraries to your requirements.txt file:
* dj-database-url
* whitenoise

You don't need to add [Honcho](https://github.com/nickstenning/honcho) to your dependencies but you should `pip install honcho` so you can continue to develop locally with a local .env file.

### Setup Config Vars

Add a .env file to your root project directory. Add the following variables to this file for your local environment, each on its own line in a KEY=VALUE format:
* DATABASE_URL=postgres://user:password@host:port/database
* SECRET_KEY=<secret key>
* DEBUG=True

Make sure .env is in your .gitignore so it's not committed to your GitHub repository.

Heroku should have added a postgres database automatically in your deployment. To confirm, you can run `heroku config` to look at the config vars that are currently set for your Heroku app. You should see DATABASE_URL is already there. Run `heroku config:set KEY=VALUE` for SECRET_KEY, preferably different from your local environment.

### Configure settings.py

Add the following to your settings.py file for your Django app:

```
import dj_database_url

assert 'SECRET_KEY' in os.environ, 'Set SECRET_KEY in your .env file!'
SECRET_KEY = os.environ['SECRET_KEY']

DEBUG = os.environ.get('DEBUG', False)

ALLOWED_HOSTS = [
    'localhost',
    '<app name>.herokuapp.com',
]

DATABASES = {
    'default': dj_database_url.config()
}

STATIC_ROOT = os.path.join(BASE_DIR, 'staticfiles')
STATIC_URL = '/static/'

# Extra places for collectstatic to find static files.
STATICFILES_STORAGE = 'whitenoise.django.GzipManifestStaticFilesStorage'
```

Everything should be working, test by running `honcho start` locally.

### Run database migrations

#### Local
`heroku local:run python manage.py migrate`
`heroku local:run python manage.py loaddata ideas/fixtures/concepts.json`

#### Heroku
`heroku run python manage.py migrate`
`heroku run python manage.py loaddata ideas/fixtures/concepts.json`
