# Why template overrides?

As noted in the [[overview|https://github.com/akeeba/sociallogin/wiki/Overview-of-the-Social-Login-system]], the default way for integrating Social Login buttons to your site is with the automatic button injection. While this is a good, simple start for basic sites it's not looking very clean and may outright break if you have more advanced login modules. For example, any kind of popup / dialog box login will be most likely broken with automatic button injection.

The method we strongly recommend is template overrides. If you are not sure what this means, check out [the official documentation on template overrides](https://docs.joomla.org/How_to_override_the_output_from_the_Joomla!_core). This page assumes you know how to use this fundamental Joomla! customisation feature.

# Adding login buttons

Login buttons need to be added to the login modules and the login pages of your site.

> **IMPORTANT!** Remember to set `Add buttons to login page` to No in the system plugin's configuration.

In the template override of your module you need to add the following code wherever you want the login buttons to appear:

```php
<?php if (class_exists('SocialLoginHelperIntegrations')) echo SocialLoginHelperIntegrations::getSocialLoginButtons() ?>
```

If your login module defines a custom URL to redirect to after logging in, let's say `$this->successURL`, modify the line above to read

```php
<?php if (class_exists('SocialLoginHelperIntegrations')) echo SocialLoginHelperIntegrations::getSocialLoginButtons($this->successURL) ?>
```

> **WARNING!** Replace `$this->successURL` with the actual variable name used by your module. Most likely it's something different. If unsure, check its documentation or consult its developer.

If your login module _also_ defines a custom URL to redirect to if there's an error logging in, let's say `$this->failureURL`, modify the line above to read

```php
<?php if (class_exists('SocialLoginHelperIntegrations')) echo SocialLoginHelperIntegrations::getSocialLoginButtons($this->successURL, $this->failureURL) ?>
```

> **WARNING!** Replace `$this->successURL` and `$this->failureURL` with the actual variable names used by your module. Most likely it's something different. If unsure, check its documentation or consult its developer.
