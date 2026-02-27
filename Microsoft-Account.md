# Overview

The **Akeeba Social Login - Microsoft Account integration** plugin allows user on your site to use their Microsoft Account to login or register a user account on your site.

_This feature is available since version 2.0.2._

## Setup on Microsoft

**DISCLAIMER**: This part of our documentation describing the interaction with a third party service is for information purposes only. It should be treated as indicative and used at your own risk. Akeeba Ltd can only attest that this part of the documentation has been the faithful transcription of the steps we took _at the time of its writing_. We strongly recommend that you consult the documentation of the third party service for accurate instructions. Should the behavior of the third party service differ from what is published in our documentation you should consult the support of the third party service provider. Do not seek support from us for such matters; Akeeba Ltd cannot provide support for third party services, is not responsible for or notified about any changes in said services, nor is it obligated to update the documentation pursuant such changes.

Starting mid-2020, Microsoft offers two ways to implement the login with a Microsoft Account. Both ways require creating a free of charge application in Microsoft's cloud services.

* **Live SDK App** This method is _deprecated_. You can no longer create a new Live SDK application unless you had already created one in the past.
* **Microsoft Azure Entra ID App** (formerly Microsoft Azure Active Directory). This is the new method. You create an application through the Microsoft Azure Portal.

**If you were using this plugin before and it suddenly stopped working for you after upgrading** please edit the plugin and change the Application type to Live SDK, then click on Save & Close.

### Using the plugin with a Live SDK app (DEPRECATED - DO NOT USE FOR NEW SITES)

Before you can use Microsoft Account login on your site you must create a Microsoft Live SDK "app". Even though it sounds scary, a Microsoft Live SDK App is simply a way for you to get a set of access codes which let you identify your site on Microsoft Live.

Go to the [Microsoft Application Registration Portal](https://apps.dev.microsoft.com/#/appList). Under Live SDK applications click on **Add an app** button.

Enter a Name. This what the visitors to your site will see when logging in with their Microsoft account. Click on Create Application.

On the next page copy the Application Id and Application Secret. You will need to enter them in the plugin.

Under Target Domain you must enter your site's domain e.g. `www.example.com`. Do not enter the protocol (e.g. `https://`) or the path to your site. Just the domain name.

Next to Redirect URLs click on Add URL. Enter a URL like `https://www.example.com/index.php` where `http://www.example.com` MUST be replaced with your site's URL. For example, if your site is accessible at `https://www.abrandnewsite.com/mysite` then the Callback URL field must be `https://www.abrandnewsite.com/mysite/index.php`. The URL _must_ start with `https://` (it's a Microsoft requirement).

Click on the Save button.

Now go back to your site and edit the plugin.

Under Application Type select Live SDK.

In the Microsoft Live SDK App Client ID field enter the Application ID you copied above. Likewise, in the Microsoft Live SDK App Secret field enter the Application Secret you copied above.

### Microsoft Azure Entra ID (formerly Azure Active Directory)

First, go to the [Microsoft Azure Portal](https://portal.azure.com/). You can log into the Azure Portal with any Microsoft account, be it personal, one provided by your organization/school or one you created with Microsoft 365 (formerly Office 365).

You can check which account you are logged in from the top right corner of the Portal page. Make sure you are under the correct user account. Otherwise click on the account name at the top right and choose the correct account or "Sign in with a different account".

Azure has different "directories". If you have a personal account you already have a default directory and you can skip the rest of this paragraph. If you have an organization account or are otherwise an administrator to more than one Azure tenants you may have multiple directories you can access. Click on your account at the top right of the page. Please choose the directory you want to create the application in using the Switch directory link.

At the top of the page there is a search box. Click on it and type `Microsoft Entra ID` in it. Click on the Microsoft Entra ID entry under Services in the search results.

In the new page, from the left hand side, select App Registrations under Manage.

From the toolbar at the top of the main page area select New registration. Here are the options you need to provide:

* **Name** This is what your users will see. Enter something that describes your site.
* **Supported account types**. Select "Accounts in any organizational directory (Any Azure AD directory - Multitenant) and personal Microsoft accounts (e.g. Skype, Xbox)". This is _very important_ and cannot be changed later. The option we recommend allows you to log in anyone with a Microsoft account, regardless of whether they belong to your organization, a different organization or have a personal Microsoft account.
* **Redirect URI**. From the drop-down select Web. In the box enter a URL like `https://www.example.com/index.php/aksociallogin_finishLogin/microsoft.raw` where `http://www.example.com` MUST be replaced with your site's URL. For example, if your site is accessible at `https://www.abrandnewsite.com/mysite` then the Callback URL field must be `https://www.abrandnewsite.com/mysite/index.php/aksociallogin_finishLogin/microsoft.raw`. The URL _must_ start with `https://` (it's a Microsoft requirement).

Note that the `/aksociallogin_finishLogin/microsoft.raw` in the URL is a _magic route_ handled by the SocialLogin system plugin. You do not need to and **MUST NOT** create any menu item with the alias `aksociallogin_finishLogin` in any of your menus.

ℹ️ **Pro Tip**. If you are not sure what the URL looks like, in newer versions of SocialLogin you can find that URL in the plugin configuration page itself. It is displayed as “Callback URL”.

Now click on the blue Register button at the bottom of the page. You will see a page like the following:

[[images/microsoft/ms_app_registration.png]]

Note down the "Application (client) ID". You will need it later to set up the plugin.

From the left hand menu select API Permissions. In the new page click on Add a permission from the toolbar in the main area.

In the slide-over select Microsoft Graph, then Delegated Permissions. Under the "OpenId permissions" select `email`, `offline_access`, `openid` and `profile`.

Click the blue Add permissions button.

From the left hand sidebar select Certificates & Secrets. Under Client Secrets click on the New Client Secret button.

Add a description (this is just for you, nobody else sees it) and select Never under Expires. Then click on the Add button.

**Very important:** Copy the Value presented to you. This is the last time you'll see it and you need it to configure the SocialLogin plugin.

Now go back to your site and edit the plugin.

Under Application Type select **Azure AD**.

In the Application (client) ID enter the application ID we told you to note down when creating the app registration.

In the Client Secret Value paste the value we told you to copy when you created a new Client Secret.

## Plugin options

**Application Type**
Select the kind of application type you have created. Choose Live SDK if you used the [Microsoft Application Registration Portal](https://apps.dev.microsoft.com/#/appList). Select Azure AD if you used the [Microsoft Azure Portal](https://portal.azure.com/).

**Application (Client) ID**
_Shown only when Application Type is set to Azure AD_.
Enter the _Application (client) ID_ for your Azure AD app registration. You can find it in the Azure Portal, Azure Active Directory, App Registrations page when you click on your app.

**Client Secret Value**
_Shown only when Application Type is set to Azure AD_.
Enter the client secret _Value_ you created in the Azure Portal, Azure Active Directory, App Registrations, Certificates & secret. Do note that the Value is only shown when you create a new client secret. If you have not copied it down you will simply need to create a new client secret. Your application can have more than one secrets.

**Microsoft Live SDK App Client ID**
_Shown only when Application Type is set to Live SDK_.
Enter the _Application ID_ for your custom Microsoft Live SDK Application here. See the previous section for creating a Microsoft Live SDK Application.

**Microsoft Live SDK App Client Secret**
_Shown only when Application Type is set to Live SDK_.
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

**Login buttons can be shown in**
In which part(s) of your site do you want to allow showing the Social Login buttons? For more information on how this feature works please consult [the “Hiding in the frontend or backend” documentation page](Hiding-in-the-frontend-or-backend).