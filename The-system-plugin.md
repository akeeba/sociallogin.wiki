The system plugin `System - Akeeba Social Login` is responsible for loading the code of the social login system and rendering the necessary login and link / unlink buttons. It must be published for the Social Login system to work.

## Joomla 3

Its options control the automatic button injection in specific pages. We strongly recommend using [[custom template overrides|Integrating with template overrides]] for optimal presentation.

The options of the plugin are:

**Frontend Login Modules' names**. Akeeba Social Login can inject the login buttons at the end of a login module's regular HTML output. However, it needs to know which modules are used for login. You can do that by giving a comma-separated list of Joomla! module names in this option, e.g. `mod_login, mod_myfancylogin` etc. The name of a module is the same as its folder name inside the site's `modules` folder. Set this option to `none` -or anything else that doesn't start with `mod_`- to disable this feature so that you can use [[custom template overrides|Integrating with template overrides]].

**Frontend Login Modules' names**. Same as above, but for the backend (administrator) login. By default this is set to `none` which disables this feature. If you want to allow login to your site's backend using SocialLogin please set this to `mod_login`. This is the only possible backend login module in Joomla! 3. Please remember that if you set the _Add buttons to login page_ option below to _No_ you _must_ apply template overrides to the backend `mod_login` module for Social Login to work with it.

**Add buttons to login page**. When enabled Akeeba Social Login will add social login buttons at the end of the HTML output of the Log In page of Joomla!'s com_users component. The aesthetic result may be a bit off since the buttons are rendered below the Forgot your username links. We recommend that you set this option off and use [[custom template overrides|Integrating with template overrides]] instead.

**Add buttons to user account page**. When enabled the link / unlink buttons are added to the user account edit page as long as it's rendered by Joomla's com_users component. Adding extra field to that page requires injecting an XML form on the fly which is only possible through the plugin. Therefore we do not recommend turning this option off. However, if you do not want to allow users to link / unlink their Joomla! user account with their social media accounts OR if you have a third party extension handling the user profile and you want to use [[custom template overrides|Integrating with template overrides]] with it you can disable this option.

## Joomla 4

Its options control the behavior of SocialLogin plugins.

The options of the plugin are:

**Add buttons to user account page**. When enabled the link / unlink buttons are added to the user account edit page as long as it's rendered by Joomla's com_users component. Adding extra field to that page requires injecting an XML form on the fly which is only possible through the plugin. Therefore we do not recommend turning this option off. However, if you do not want to allow users to link / unlink their Joomla! user account with their social media accounts OR if you have a third party extension handling the user profile and you want to use [[custom template overrides|Integrating with template overrides]] with it you can disable this option.

**Show the don't remind field in the user account page**. By default, SocialLogin displays a rather obtrusive reminder message in the user profile page reminding the user to link a social network account when they have not done so already. This option adds a button to dismiss this message _without_ linking a social network account.

**User Group when social network account is linked**. Optional. Users who have linked a social media account will be _dynamically_ added to this user group. “Dynamically” means that this connection is not recorded in the database. The user appears to be in that user group only throughout their session. This allows you to target modules, menu items etc only to users who have already linked their account to a SocialLogin provider.

**User Group when social network account is NOT linked**. Optional. Users who have not yet linked a social media account will be _dynamically_ added to this user group. “Dynamically” means that this connection is not recorded in the database. The user appears to be in that user group only throughout their session. This allows you to target modules, menu items etc only to users who have not yet linked their account to a SocialLogin provider.