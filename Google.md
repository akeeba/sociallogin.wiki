# Overview 

The **Akeeba Social Login - Google integration** plugin allows user on your site to use their Google account to login or register a user account on your site.

Please note that Google, GMail, Google+, YouTube and other Google properties have a unified login. Google uses the terms Google account and Google+ account interchangeably. 

# Setup on Google

Before you can use Google Login on your site you must create a Google API Project. Even though it sounds scary, a Google API Project is simply a way for you to get a set of access codes which let you identify your site on Google.

Start by visiting the [Google APIs site](https://console.developers.google.com/projectselector/apis/library). In the popup dialog click on **Create a project**.

![Google API Manager](images/google/api_manager.png)

A popup opens. 

![Create New App](images/google/new_project.png)

In the popup enter a name for your API project. This is only visible to you. Next, press the **Create** link to create your API project.
 
 On the sidebar click on **Credentials**. Ignore the popup which, confusingly, is not actually a popup.

![Product Setup](images/google/consent_setup.png)

This is where you set up the user-facing aspect of your login page.

Yuu need to fill in the **Product name shown to users** which is what their users see when they are logging in to your site. You also need to enter the **Homepage URL**, i.e. the address of your site.

Keep in mind that you will eventually need to fill in the **Privacy policy URL**. You can use a free privacy policy generator tool to create one on your site.

Finally click on the **Save** button at the bottom of that page to create the consent screen.

![Product Setup](images/google/create_credentials.png)

Back to the Credentials page, click on the _Create Credentials_ popup and select _OAuth Client ID_.

![Product Setup](images/google/create_credentials2.png)

Under *Application type* select *Web application.

Find the *Authorized redirect URIs* option. You will need to enter a URL in the form `http://www.example.com/index.php?option=com_ajax&group=sociallogin&plugin=google&format=raw` replacing `http://www.example.com` with the real URL of your site.

Now click the **Create** button.

You will see your client ID and client secret. Note them down. You'll need to enter them in the plugin options later.

![Product Setup](images/google/dashboard.png)

Now click on the **Dashboard** link from the sidebar and then click on the **Enable API** link.

![Enable API](images/google/enable_api.png)

In the search bar type `google+ API` and then click on the **Google+ API** result.

![Really Enable the API](images/google/really_enable.png)

In the next page click on **Enable API** to confirm your choice.

A keen observer may have noticed that we enabled Google+ API access. This is required to read the name and email address of any Google account, no matter if they are using Google+ or not. That's because under the hood all Google accounts are Google+ accounts and they use the same API to deliver the basic account information.

## Useful information about the *Valid OAuth redirect URIs*

Google is looking for an **exact match** of the redirect URL being sent to it by your site. Here are some gotchas regarding this requirement and how to deal with them:

* If you have a site which is accessible through BOTH an `http://` and an `https://` URL you will need to enter both URL variations, with and without HTTPS. For example `http://www.example.com/index.php?option=com_ajax&group=sociallogin&plugin=google&format=raw` for the plain HTTP version of your site and `https://www.example.com/index.php?option=com_ajax&group=sociallogin&plugin=google&format=raw`
* If your site is accessible through multiple domain / subdomain names you will need to enter the URLs for each and every domain / subdomain. For example, if your site is available through example.com (without www in front!), www.example.com (with www in front) and www.example.net (different domain name, note it's .net instead of .com!) you will need to enter THREE URLs there, `http://example.com/index.php?option=com_ajax&group=sociallogin&plugin=google&format=raw`, `http://www.example.com/index.php?option=com_ajax&group=sociallogin&plugin=google&format=raw` and `http://www.example.net/index.php?option=com_ajax&group=sociallogin&plugin=google&format=raw`. Of course if you have HTTP and HTTPS on each domain you will need to also add the HTTPS versions of these three URLs for a total of _six (6)_ URLs.
* If your site is installed in a subdirectory you must use the full path to your site. For example, if your site is installed in http://www.example.com/joomla the URL you need to enter here is `http://www.example.com/joomla/index.php?option=com_ajax&group=sociallogin&plugin=google&format=raw`
* You CAN set up localhost URLs here to test this feature on your local development site. For example, if your site is installed in http://localhost/joomla_test you need to enter here is `http://localhost/joomla_test/index.php?option=com_ajax&group=sociallogin&plugin=google&format=raw`
* Your site MUST NOT convert these callback URLs to SEF URLs. The plugin itself is designed to never do that but some overzealous SEF / SEO plugins may end up doing that. If you get a message from Google about the callback URL not being allowed try disabling all SEO / SEF plugins on your site. If that helped please ask its developer to add an exception for com_ajax URLs (URLs to com_ajax must NEVER be translated to SEF format).

# Plugin options

**Google Client ID**
Enter the App ID for your custom Google API project here. See the previous section for creating a Google API project.

**Google Client Secret**
Enter the App Secret for your custom Google API project here. See the previous section for creating a Google API project.

**Allow social login to non-linked accounts**
When enabled allows users to log in despite not having linked their Google account to their site user account. Their Google account's email address must be the same as the email account they use on your site.

**Create new user accounts**
Creates a new Joomla! user when a user tries to log in via Google but there is no Joomla! user account associated with that email or Google User ID. If user registration is disabled no account will be created and an error will be raised. The new Joomla! user will have a username derived from the Google account's name, the same email address as the Google account and a long, random password (which the user can change once they have logged in). Set this to No to prevent creation of user accounts through Google login.

**Ignore Joomla! setting for creating user accounts**
When both this option and the _Create new user accounts_ option above are enabled a new user will always be created, even if you have disabled user registration in the options of Joomla's Users page. This is useful to prevent anyone from registering to your site _unless_ they have a Google account.

**Bypass user validation**
_Only applies when creating new user accounts._ When enabled the new user will be created active, without going through the Joomla! user account validation. This means that no account activation email will be sent to the user or the administrators of the Joomla! site. This makes perfect sense since Google has already verified that the user is in control of the email address they are using with their Google account.

**Button styling**
When enabled custom CSS for login, link and unlink button styling will be output to the page header. Disable this option if you intend to use your own CSS to style the buttons.

**Icon class**
The icon CSS class to use in the login, link and unlink buttons. Useful to use an icon font such as FontAwesome or Glyphicons to render the logo. If it's left empty, a PNG image with the Google logo will be used instead.

> **ATTENTION!** Google branding guidelines demand that you use the colorful G logo in a square white background. Using an icon font may violate Google's requirements and, in extreme cases, make you lose the ability to login through Google.
