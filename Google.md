# Overview 

The **Akeeba Social Login - Google integration** plugin allows user on your site to use their Google account to login or register a user account on your site.

Please note that Google, GMail, YouTube and other Google properties have a unified login.

Since January 2019 Google+ has become obsolete. This plugin was updated to use Google's OpenID implementation instead. First, this means that you need to update your Google API Project to use the People API instead of the new defunct Google+ API. Moreover, this means that the unique ID stored in the database for each user previously logged in with Google has changed. Google provides no upgrade path :frowning_face: Your users will have to log in with their username and password and then relink their accounts with Google. Yes, it sucks, we can't do anything about it; try complaining to Google and see if they care...

# Setup on Google

**DISCLAIMER**: This part of our documentation describing the interaction with a third party service is for information purposes only. It should be treated as indicative and used at your own risk. Akeeba Ltd can only attest that this part of the documentation has been the faithful transcription of the steps we took _at the time of its writing_. We strongly recommend that you consult the documentation of the third party service for accurate instructions. Should the behavior of the third party service differ from what is published in our documentation you should consult the support of the third party service provider. Do not seek support from us for such matters; Akeeba Ltd cannot provide support for third party services, is not responsible for or notified about any changes in said services, nor is it obligated to update the documentation pursuant such changes.

Before you can use Google Login on your site you must create a Google API Project. Even though it sounds scary, a Google API Project is simply a way for you to get a set of access codes which let you identify your site on Google.

Start by visiting the [Google APIs site](https://console.developers.google.com/projectselector/apis/library). 

From the top of the page click on the "Select a project" drop-down.

In the popup dialog click on **New Project**.

A new page opens. Towards its top click on the **New Project** link (yes, yes, you already created on a New Project link but this is a different New Project link – ask Google, it doesn't make sense to me either!).

A new page opens. 

In this page enter a name for your API project. This is only visible to you. Next, press the **Create** link to create your API project.
 
On the sidebar (the "hamburger" menu) click on **API and Services** to expand the menu, then click on **Credentials**. 

If you are told that you need to select a project, look at the top of the page. Click on the "Select a project" drop-down and select the project you just created.

Click on the Configure Consent Screen button. This is where you set up the user-facing aspect of your login page.

For the User Type select External. This allows anyone with a Google account to log in to your site. Click on Create.

You need to fill in the **Application Name** which is what their users see when they are logging in to your site. Fill out the rest of the information on the page with the following notes:
* Authorized Domains must include the domain name(s) your site(s) are hosted on, without the www bit in front.
* You must enter the Application Homepage Link, Application Privacy Policy Link and Application Terms of Service Link all of which must be different.

Finally click on the **Save** button at the bottom of that page to create the consent screen.

Now it will ask you what kind of credentials you want to create. If it doesn't, and you're back in the Credentials page, click on the _Create Credentials_ popup, then select _OAuth Client ID_.

IN either case you see an *Application type* selection. Select *Web application*.

Find the *Authorized redirect URIs* option. You will need to enter a URL in the form `http://www.example.com/index.php?option=com_ajax&group=sociallogin&plugin=google&format=raw` replacing `http://www.example.com` with the real URL of your site.

ℹ️ **Pro Tip**. If you are not sure what the URL looks like, in newer versions of SocialLogin you can find that URL in the plugin configuration page itself. It is displayed as “Callback URL”.

Now click the **Create** button.

You will see your client ID and client secret. Note them down. You'll need to enter them in the plugin options later.

Now click on the **Dashboard** link from the sidebar and then click on the **Enable API** link.

In the search bar type `People API` and then click on the **People API** result.

In the next page click on **Enable API** to confirm your choice.

## Useful information about the *Valid OAuth redirect URIs*

Google is looking for an **exact match** of the redirect URL being sent to it by your site. Here are some gotchas regarding this requirement and how to deal with them:

* If you have a site which is accessible through BOTH an `http://` and an `https://` URL you will need to enter both URL variations, with and without HTTPS. For example `http://www.example.com/index.php?option=com_ajax&group=sociallogin&plugin=google&format=raw` for the plain HTTP version of your site and `https://www.example.com/index.php?option=com_ajax&group=sociallogin&plugin=google&format=raw`
* If your site is accessible through multiple domain / subdomain names you will need to enter the URLs for each and every domain / subdomain. For example, if your site is available through example.com (without www in front!), www.example.com (with www in front) and www.example.net (different domain name, note it's .net instead of .com!) you will need to enter THREE URLs there, `http://example.com/index.php?option=com_ajax&group=sociallogin&plugin=google&format=raw`, `http://www.example.com/index.php?option=com_ajax&group=sociallogin&plugin=google&format=raw` and `http://www.example.net/index.php?option=com_ajax&group=sociallogin&plugin=google&format=raw`. Of course if you have HTTP and HTTPS on each domain you will need to also add the HTTPS versions of these three URLs for a total of _six (6)_ URLs.
* If your site is installed in a subdirectory you must use the full path to your site. For example, if your site is installed in http://www.example.com/joomla the URL you need to enter here is `http://www.example.com/joomla/index.php?option=com_ajax&group=sociallogin&plugin=google&format=raw`
* You CAN set up localhost URLs here to test this feature on your local development site. For example, if your site is installed in http://localhost/joomla_test you need to enter here is `http://localhost/joomla_test/index.php?option=com_ajax&group=sociallogin&plugin=google&format=raw`
* You CAN NOT use a non-public top level domain such as `.dev` or `.web`. The only local testing option allowed by Google is `localhost`.
* Your site MUST NOT convert these callback URLs to SEF URLs. The plugin itself is designed to never do that but some overzealous SEF / SEO plugins may end up doing that. If you get a message from Google about the callback URL not being allowed try disabling all SEO / SEF plugins on your site. If that helped please ask its developer to add an exception for com_ajax URLs (URLs to com_ajax must NEVER be translated to SEF format).

## Server firewalls blocking the Google login response

When Google sends the user back to your site, the URL always includes a `scope` parameter listing what the user agreed to share, for example `scope=email profile https://www.googleapis.com/auth/userinfo.profile openid`. Some hosts run a server-level firewall (usually mod_security with the OWASP Core Rule Set) which mistakes the `.profile` part for an attempt to read a server configuration file called `.profile`, and blocks the request with a "403 Forbidden" error.

You may never see that 403 error. On some hosts the error page is handed over to Joomla, which goes on to handle the login anyway. Depending on your version of Social Login, the visible symptoms are:

* Linking a Google account from your site's backend takes you to the frontend of your site with the message "The social network login failed. Please try logging in again." Social Login 4.11.1 and later work around this.
* After a few Google logins, your host's firewall may block the IP address of the user who was logging in. This can happen with any version of Social Login; it can only be fixed by your host.

If you see either of these, ask your host to check their mod_security logs for blocked requests to `index.php?option=com_ajax&group=sociallogin&plugin=google` and to add an exception for that rule on your site. Please do not ask us to remove the `.profile` part: it's added by Google, not by our software.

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

**Login buttons can be shown in**
In which part(s) of your site do you want to allow showing the Social Login buttons? For more information on how this feature works please consult [the “Hiding in the frontend or backend” documentation page](Hiding-in-the-frontend-or-backend).