# Overview 

The **Akeeba Social Login - Microsoft Account integration** plugin allows user on your site to use their Microsoft Account to login or register a user account on your site.

_This feature is available since version 2.0.2._

# Setup on Microsoft 

**DISCLAIMER**: This parts of our documentation describing the interaction with a third party service is for information purposes only. It should be treated as indicative and used at your own risk. Akeeba Ltd can only attest that this part of the documentation has been the faithful transcription of the steps we took _at the time of its writing_. We strongly recommend that you consult the documentation of the third party service for accurate instructions. Should the behavior of the third party service differ from what is published in our documentation you should consult the support of the third party service provider. Do not seek support from us for such matters; Akeeba Ltd cannot provide support for third party services, is not responsible for or notified about any changes in said services, nor is it obligated to update the documentation pursuant such changes.

Before you can use Microsoft Account login on your site you must create a Microsoft Live SDK "app". Even though it sounds scary, a Microsoft Live SDK App is simply a way for you to get a set of access codes which let you identify your site on Microsoft Live.

Go to the [Microsoft Application Registration Portal](https://apps.dev.microsoft.com/#/appList). Under Live SDK applications click on **Add an app** button.

Enter a Name. This what the visitors to your site will see when logging in with their Microsoft account. Click on Create Application.

On the next page copy the Application Id and Application Secret. You will need to enter them in the plugin.

Under Target Domain you must enter your site's domain e.g. `www.example.com`. Do not enter the protocol (e.g. `https://`) or the path to your site. Just the domain name.

Next to Redirect URLs click on Add URL. Enter a URL like `https://dev3.local.web/index.php` where `http://www.example.com` MUST be replaced with your site's URL. For example, if your site is accessible at `https://www.abrandnewsite.com/mysite` then the Callback URL field must be `https://www.abrandnewsite.com/mysite/index.php`. The URL _must_ start with `https://` (it's a Microsoft requirement).

Click on the Save button.

Now go back to your site and edit the plugin.

In the Microsoft Live SDK App Client ID field enter the Application ID you copied above. Likewise, in the Microsoft Live SDK App Secret field enter the Application Secret you copied above.

# Plugin options

**Microsoft Live SDK App Client ID**
Enter the _Application ID_ for your custom Microsoft Live SDK Application here. See the previous section for creating a Microsoft Live SDK Application.

**Microsoft Live SDK App Client Secret**
Enter the _Application Secret_ for your custom Microsoft Live SDK Application here. See the previous section for creating a Microsoft Live SDK Application.

**Allow social login to non-linked accounts**
When enabled allows users to log in despite not having linked their Microsoft account to their site user account. Their Microsoft account's email address must be the same as the email account they use on your site.

**Create new user accounts**
Creates a new Joomla! user when a user tries to log in via Microsoft but there is no Joomla! user account associated with that email or Microsoft User ID. If user registration is disabled no account will be created and an error will be raised. The new Joomla! user will have a username derived from the Microsoft account's name, the same email address as the Microsoft account and a long, random password (which the user can change once they have logged in). Set this to No to prevent creation of user accounts through Microsoft login.

**Ignore Joomla! setting for creating user accounts**
When both this option and the _Create new user accounts_ option above are enabled a new user will always be created, even if you have disabled user registration in the options of Joomla's Users page. This is useful to prevent anyone from registering to your site _unless_ they have a Microsoft account.

**Bypass user validation**
_Only applies when creating new user accounts._ When enabled the new user will be created active, without going through the Joomla! user account validation. This means that no account activation email will be sent to the user or the administrators of the Joomla! site. This makes perfect sense since Microsoft has already verified that the user is in control of the email address they are using with their Microsoft account.

**Button styling**
When enabled custom CSS for login, link and unlink button styling will be output to the page header. Disable this option if you intend to use your own CSS to style the buttons.

**Icon class**
The icon CSS class to use in the login, link and unlink buttons. Useful to use an icon font such as FontAwesome or Glyphicons to render the logo. If it's left empty, a PNG image with the Microsoft logo will be used instead.
