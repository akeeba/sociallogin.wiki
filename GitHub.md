# Overview 

The **Akeeba Social Login - GitHub integration** plugin allows user on your site to use their GitHub account to login or register a user account on your site.

# Setup on GitHub

**DISCLAIMER**: This part of our documentation describing the interaction with a third party service is for information purposes only. It should be treated as indicative and used at your own risk. Akeeba Ltd can only attest that this part of the documentation has been the faithful transcription of the steps we took _at the time of its writing_. We strongly recommend that you consult the documentation of the third party service for accurate instructions. Should the behavior of the third party service differ from what is published in our documentation you should consult the support of the third party service provider. Do not seek support from us for such matters; Akeeba Ltd cannot provide support for third party services, is not responsible for or notified about any changes in said services, nor is it obligated to update the documentation pursuant such changes.

Before you can use GitHub login on your site you must create a GitHub "app". Even though it sounds scary, a GitHub App is simply a way for you to get a set of access codes which let you identify your site on GitHub.

Start by visiting the Settings page of your user account or organization. Click on **Developer Settings**, **OAuth Apps** in the right hand sidebar.

In the new page enter an application name and description for your app. These are shown to your site's visitors. Choose something which explains to them that they are logging into your site.

In the Homepage URL field enter the URL to your site. Ideally, this should be a landing page explaining that you are asking for GitHub access to let your users log in and link to your privacy policy and / or terms of service pages if applicable.

In the Authorization callback URL field use `http://www.example.com/index.php?option=com_ajax&group=sociallogin&plugin=github&format=raw` where `http://www.example.com` MUST be replaced with your site's URL. For example, if your site is accessible at `http://www.abrandnewsite.com/mysite` then the Callback URL field must be `http://www.abrandnewsite.com/mysite/index.php?option=com_ajax&group=sociallogin&plugin=github&format=raw`.

ℹ️ **Pro Tip**. If you are not sure what the URL looks like, in newer versions of SocialLogin you can find that URL in the plugin configuration page itself. It is displayed as “Callback URL”.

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
Creates a new Joomla! user when a user tries to log in via GitHub but there is no Joomla! user account associated with that email or GitHub User ID. If user registration is disabled no account will be created and an error will be raised. The new Joomla! user will have a username derived from the GitHub account's name, the same email address as the GitHub account and a long, random password (which the user can change once they have logged in). Set this to No to prevent creation of user accounts through GitHub login.

**Ignore Joomla! setting for creating user accounts**
When both this option and the _Create new user accounts_ option above are enabled a new user will always be created, even if you have disabled user registration in the options of Joomla's Users page. This is useful to prevent anyone from registering to your site _unless_ they have a GitHub account.

**Bypass user validation**
_Only applies when creating new user accounts._ When enabled the new user will be created active, without going through the Joomla! user account validation. This means that no account activation email will be sent to the user or the administrators of the Joomla! site. This makes perfect sense since GitHub has already verified that the user is in control of the email address they are using with their GitHub account.

**Button styling**
When enabled custom CSS for login, link and unlink button styling will be output to the page header. Disable this option if you intend to use your own CSS to style the buttons.

**Icon class**
The icon CSS class to use in the login, link and unlink buttons. Useful to use an icon font such as FontAwesome or Glyphicons to render the logo. If it's left empty, a PNG image with the GitHub logo will be used instead.

**Login buttons can be shown in**
In which part(s) of your site do you want to allow showing the Social Login buttons? For more information on how this feature works please consult [the “Hiding in the frontend or backend” documentation page](Hiding-in-the-frontend-or-backend).