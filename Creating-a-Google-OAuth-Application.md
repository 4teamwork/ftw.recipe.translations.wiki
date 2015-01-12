The `bin/translations`'s `upload` and `download` commands sync the translations with a Google Drive spreadsheet. For authenticating with Google Drive using OAuth2, a Google Application needs to be created, providing access tokens.
The user then grants the application to access the Google Drive documents.

The created application may be used for multiple users. The application's secrets should not allow access to any part of Googles services, but they should not be made public because the application has a quota which might be misused by others when made public.

# Creating the application

The application needs to be created in the [Google API Developers Console](https://code.google.com/apis/console#:access).

1. In your API Project, create a new client ID under `Credentials`:

![Create a new client ID](https://f.cloud.github.com/assets/7469/2001574/5932bc08-85b8-11e3-8838-1c3810fc5f8c.png)

2. Select `Installed Application` of type `Other`:

![screenshot2](https://f.cloud.github.com/assets/7469/2001575/593333fe-85b8-11e3-9565-49472bde0f7f.png)

3. Select your Email address and define a `Product Name` in the `Consent screen`:

![screenshot3](https://f.cloud.github.com/assets/7469/2001585/e81e27cc-85b8-11e3-8e8c-ba17b2039771.png)

4. Download the JSON file and place it under `~/.buildout/ftw.recipe.translations.json`:

![screenshot4](https://f.cloud.github.com/assets/7469/2001584/e81cd7d2-85b8-11e3-9daf-8af3a76f671b.png)
