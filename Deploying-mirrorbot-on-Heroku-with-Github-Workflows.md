# Pre-requisites
* [Token Pickle](https://github.com/The-ey3/mirrorbot/blob/main/README.md#getting-google-oauth-api-credential-file)<br>
* [Github account](https://github.com/login)<br>
* [Heroku account](https://dashboard.heroku.com)<br>
   * Recommended to use 1 App in 1 Heroku account.
    * Don't use bin/fake credits card, because your Heroku account will get banned (when creating Heroko account it will not ask u Payment section, but don't **Try like that**).
    * Heroku is free service, so don't expect too much. <br>
 * Text editor **(Notepad++ or VS Code)**

# Deployment
1. Star and Fork [this repo](https://github.com/The-ey3/mirrorbot) then upload token.pickle to your forks, or you can upload your token.pickle to your Index and put your token.pickle link to `TOKEN_PICKLE_URL` (Recommended) (NOTE: If you don't upload token.pickle uploading will not work, it will give an error then don't blame me).

2. Go to Repository `Settings` -> `Secrets`

![](https://i.ibb.co/xLW6L34/Secrets.jpg)

3. Add the below Required Variables one by one by clicking `New Repository Secret` everytime.

* HEROKU_EMAIL: Heroku Account Email Id in which the above app will be deployed

* HEROKU_API_KEY: Your Heroku API key, get it from [Heroko Dashborad](https://dashboard.heroku.com/account)

* HEROKU_APP_NAME: Your Heroku app name, Name Must be unique

* CONFIG_FILE_URL: Fill [This](https://gist.githubusercontent.com/The-ey3/6a08a68010a36c7ccba26aa1a7d2a271/raw/090c8ac59bf7689a2117e5eb2bd3eff5c672fcdf/config.env) in any text editor. Remove the` _____REMOVE_THIS_LINE_____=True` line and fill the variables. For details about config you can see [Here](https://github.com/The-ey3/mirrorbot#setting-up-config-file). Go to https://gist.github.com and paste your config data. Rename the file to `config.env` then create secret gist. Click on Raw, copy the link. This will be your `CONFIG_FILE_URL`. Refer to below images for clarity.

![](https://i.ibb.co/30yvQrS/Example-Config-env.jpg)

step 4

step 5

NOTE: Remove commit id from raw link to be able to change variables without updating the CONFIG_FILE_URL in secrets. should be in this form: https://gist.githubusercontent.com/username/gist-id/raw/config.env
Before: https://gist.githubusercontent.com/anasty17/8cce4a4b4e7f4ea47e948b2d058e52ac/raw/19ba5ab5eb43016422193319f28bc3c7dfb60f25/config.env
After: https://gist.githubusercontent.com/anasty17/8cce4a4b4e7f4ea47e948b2d058e52ac/raw/config.env
You only need to restart your bot after editing config.env Gist secret.
After adding all the above Required Variables go to Github Actions tab in your repo

Select Manually Deploy to Heroku workflow as shown below:

Example Manually Deploy to Heroku

Then click on Run workflow

Run workflow

Done! your bot will be deployed now.