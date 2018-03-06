# Overview 

The **Akeeba Social Login - GitHub integration** plugin allows user on your site to use their GitHub account to login or register a user account on your site.

# Setup on GitHub

Before you can use GitHub login on your site you must create a GitHub "app". Even though it sounds scary, a GitHub App is simply a way for you to get a set of access codes which let you identify your site on GitHub.

Start by visiting the Settings page of your user account or organization. Click **OAuth Apps** in the right hand sidebar.

In the new page enter an application name and description for your app. These are shown to your site's visitors. Choose something which explains to them that they are logging into your site.

In the Homepage URL field enter the URL to your site. Ideally, this should be a landing page explaining that you are asking for GitHub access to let your users log in and link to your privacy policy and / or terms of service pages if applicable.

In the Authorization callback URL field use `http://www.example.com/index.php?option=com_ajax&group=sociallogin&plugin=github&format=raw` where `http://www.example.com` MUST be replaced with your site's URL. For example, if your site is accessible at `http://www.abrandnewsite.com/mysite` then the Callback URL field must be `http://www.abrandnewsite.com/mysite/index.php?option=com_ajax&group=sociallogin&plugin=github&format=raw`.

Click on **Register Application** to finish the sign up process.

From the page that appears you need to copy two things:

* **Client ID** This goes into the plugin's GitHub Client ID field.
* **Client Secret** This goes into the plugin's GitHub Client Secret field.

# Plugin options

**GitHub Client ID**
Enter the _Client ID_ for your custom GitHub OAuth Application here. See the previous section for creating a GitHub Application.

**GitHub Client Secret**
Enter the _Consumer Secret (API Secret)_ for your custom GitHub OAuth Application here. See the previous section for creating a GitHub Application.

**Allow social login to non-linked accounts**
When enabled allows users to log in despite not having linked their GitHub account to their site user account. Their GitHub account's email address must be the same as the email account they use on your site.

**Create new user accounts**
Creates a new Joomla! user when a user tries to log in via GitHub but there is no Joomla! user account associated with that email or GitHub User ID. If user registration is disabled no account will be created and an error will be raised. The new Joomla! user will have a username derived from the GitHub account's name, the same email address as the GitHub account and a long, random password (which the user can change once they have logged in). Set this to No to prevent creation of user accounts through Twitter login.

**Ignore Joomla! setting for creating user accounts**
When both this option and the _Create new user accounts_ option above are enabled a new user will always be created, even if you have disabled user registration in the options of Joomla's Users page. This is useful to prevent anyone from registering to your site _unless_ they have a GitHub account.

**Bypass user validation**
_Only applies when creating new user accounts._ When enabled the new user will be created active, without going through the Joomla! user account validation. This means that no account activation email will be sent to the user or the administrators of the Joomla! site. This makes perfect sense since GitHub has already verified that the user is in control of the email address they are using with their GitHub account.

**Button styling**
When enabled custom CSS for login, link and unlink button styling will be output to the page header. Disable this option if you intend to use your own CSS to style the buttons.

**Icon class**
The icon CSS class to use in the login, link and unlink buttons. Useful to use an icon font such as FontAwesome or Glyphicons to render the logo. If it's left empty, a PNG image with the GitHub logo will be used instead.