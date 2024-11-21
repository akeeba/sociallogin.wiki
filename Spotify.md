# Overview

The **Akeeba Social Login - Spotify integration** plugin allows user on your site to use their Spotify account to login or register a user account on your site.

# Setup on Spotify

**DISCLAIMER**: This part of our documentation describing the interaction with a third party service is for information purposes only. It should be treated as indicative and used at your own risk. Akeeba Ltd can only attest that this part of the documentation has been the faithful transcription of the steps we took _at the time of its writing_. We strongly recommend that you consult the documentation of the third party service for accurate instructions. Should the behavior of the third party service differ from what is published in our documentation you should consult the support of the third party service provider. Do not seek support from us for such matters; Akeeba Ltd cannot provide support for third party services, is not responsible for or notified about any changes in said services, nor is it obligated to update the documentation pursuant such changes.

Before you can use Spotify login on your site you must create a Spotify "app". Even though it sounds scary, a Spotify App is simply a way for you to get a set of access codes which let you identify your site on Spotify.

Go to https://developer.spotify.com/dashboard and log into it with your Spotify account.

Click on Create App

In the new page enter an application name and description for your app. These are shown to your site's visitors. Choose something which explains to them that they are logging into your site.

In the Website field enter the URL to your site. Ideally, this should be a landing page explaining that you are asking for Spotify access to let your users log in and link to your privacy policy and / or terms of service pages if applicable.

In the Redirect URI field use `http://www.example.com/index.php?option=com_ajax&group=sociallogin&plugin=spotify&format=raw` where `http://www.example.com` MUST be replaced with your site's URL. For example, if your site is accessible at `http://www.abrandnewsite.com/mysite` then the Callback URL field must be `http://www.abrandnewsite.com/mysite/index.php?option=com_ajax&group=sociallogin&plugin=spotify&format=raw`.

ℹ️ **Pro Tip**. If you are not sure what the URL looks like, in newer versions of SocialLogin you can find that URL in the plugin configuration page itself. It is displayed as “Callback URL”.

Now you are in the Spotify app page.

At the top right, click on Settings.

Copy the Client ID. This needs to go into the plugin's Spotify Client ID field.

Click on View client secret below it to view and copy the client secret. This needs to go into the plugin's Spotify Client Secret field.

💡 After testing the integration works correctly remember to go to the Extension Requests of the same Settings page on Spotify to request that your application should go into production mode.

# Plugin options

**Spotify Client ID**
Enter the _Client ID_ for your custom Spotify OAuth Application here. See the previous section for creating a Spotify Application.

**Spotify Client Secret**
Enter the _Client Secret_ for your custom Spotify OAuth Application here. See the previous section for creating a Spotify Application.

**Allow social login to non-linked accounts**
When enabled allows users to log in despite not having linked their Spotify account to their site user account. Their Spotify account's email address must be the same as the email account they use on your site.

**Create new user accounts**
Creates a new Joomla! user when a user tries to log in via Spotify but there is no Joomla! user account associated with that email or Spotify User ID. If user registration is disabled no account will be created and an error will be raised. The new Joomla! user will have a username derived from the Spotify account's display name, the same email address as the Spotify account and a long, random password (which the user can change once they have logged in). Set this to No to prevent creation of user accounts through Spotify login.

**Ignore Joomla! setting for creating user accounts**
When both this option and the _Create new user accounts_ option above are enabled a new user will always be created, even if you have disabled user registration in the options of Joomla's Users page. This is useful to prevent anyone from registering to your site _unless_ they have a Spotify account.

**Bypass user validation**
_Only applies when creating new user accounts._ When enabled the new user will be created active, without going through the Joomla! user account validation. This means that no account activation email will be sent to the user or the administrators of the Joomla! site. This makes perfect sense since Spotify has already verified that the user is in control of the email address they are using with their Spotify account.

**Button styling**
When enabled custom CSS for login, link and unlink button styling will be output to the page header. Disable this option if you intend to use your own CSS to style the buttons.

**Icon class**
The icon CSS class to use in the login, link and unlink buttons. Useful to use an icon font such as FontAwesome or Glyphicons to render the logo. If it's left empty, a PNG image with the Spotify logo will be used instead.

**Login buttons can be shown in**
In which part(s) of your site do you want to allow showing the Social Login buttons? For more information on how this feature works please consult [the “Hiding in the frontend or backend” documentation page](Hiding-in-the-frontend-or-backend).