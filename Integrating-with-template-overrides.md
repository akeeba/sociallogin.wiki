# Why template overrides?

As noted in the [[overview|https://github.com/akeeba/sociallogin/wiki/Overview-of-the-Social-Login-system]], the default way for integrating Social Login buttons to your site is with the automatic button injection. While this is a good, simple start for basic sites it's not looking very clean and may outright break if you have more advanced login modules. For example, any kind of popup / dialog box login will be most likely broken with automatic button injection.

The method we strongly recommend is template overrides. If you are not sure what this means, check out [the official documentation on template overrides](https://docs.joomla.org/How_to_override_the_output_from_the_Joomla!_core). This page assumes you know how to use this fundamental Joomla! customisation feature.

# A very important note on overrides

You will see that all of the code snippets below start with the code `if (class_exists('Akeeba\\SocialLogin\\Library\\Helper\\Integrations'))`. While technically not necessary we **VERY STRONGLY** recommend that you always include it. This bit makes a big difference if the Akeeba Social Login system plugin is accidentally unpublished or Joomla! cannot load it (e.g. a file got deleted, wrong file permissions, ...).

If that code bit is present and the system plugin cannot load properly or is disabled nothing will happen. You will simply not see the Social Login buttons.

If, however, you do not include that but and the system plugin cannot load properly your site will die with an PHP Fatal Error. Usually this results in a blank page. Since there's a login module in most pages of your site _and your site's administrator login page_ this can lock you out of your site _until you disable all of your template overrides which include Social Login code_.

For this reason we recommend that you'd better be safe than sorry and _always_ include that bit of code. Don't file a bug report about this because it is NOT a bug, it's how PHP works (when you ask it to use code which hasn't loaded it throws a Fatal Error because, well, _the code isn't loaded_, remember?).

# Adding login buttons

Login buttons need to be added to the login modules and the login pages of your site.

> **IMPORTANT!** Remember to set `Add buttons to login page` to No in the system plugin's configuration.

In the template override of your module you need to add the following code wherever you want the login buttons to appear:

```php
<?php if (class_exists('Akeeba\\SocialLogin\\Library\\Helper\\Integrations')) echo \Akeeba\SocialLogin\Library\Helper\Integrations::getSocialLoginButtons() ?>
```

If your login module defines a custom URL to redirect to after logging in, let's say `$this->successURL`, modify the line above to read

```php
<?php if (class_exists('Akeeba\\SocialLogin\\Library\\Helper\\Integrations')) echo \Akeeba\SocialLogin\Library\Helper\Integrations::getSocialLoginButtons($this->successURL) ?>
```

If your login module _also_ defines a custom URL to redirect to if there's an error logging in, let's say `$this->failureURL`, modify the line above to read

```php
<?php if (class_exists('Akeeba\\SocialLogin\\Library\\Helper\\Integrations')) echo \Akeeba\SocialLogin\Library\Helper\Integrations::getSocialLoginButtons($this->successURL, $this->failureURL) ?>
```

> **WARNING!** Replace `$this->successURL` and `$this->failureURL` with the actual variable names used by your module. Most likely it's something different. If unsure, check its documentation or consult its developer.

# Adding link / unlink buttons

These buttons are normally rendered by injecting a sub-form into the com_users profile edit page. This is the best way to do it for Joomla's com_users. However, if you're using a different software for managing user profile editing you will need to do a template override and add the following code:

```php
<?php if (class_exists('Akeeba\\SocialLogin\\Library\\Helper\\Integrations')) echo \Akeeba\SocialLogin\Library\Helper\Integrations::getSocialLinkButtons() ?>
```

If your third party software allows you to edit other users' profiles you will also need to pass the `JUser` object of the user account being edited. For example, if that object is in the `$this->user` variable you should change the line to:

```php
<?php if (class_exists('Akeeba\\SocialLogin\\Library\\Helper\\Integrations')) echo \Akeeba\SocialLogin\Library\Helper\Integrations::getSocialLinkButtons($this->user) ?>
```

If, instead, you are only given a numeric user ID, let's say `$this->user_id`, you should instead pass `\JFactory::getUser($this->user_id)`. Therefore the line above becomes:

```php
<?php if (class_exists('Akeeba\\SocialLogin\\Library\\Helper\\Integrations')) echo \Akeeba\SocialLogin\Library\Helper\Integrations::getSocialLinkButtons(\JFactory::getUser($this->user_id)) ?>
```

# Upgrading from version 1.x

In version 1 the integrations class was named `SocialLoginHelperIntegrations`. In version it was namespaces and got renamed to `\Akeeba\SocialLogin\Library\Helper\Integrations`.

Version 2.0.1 and later include a class alias which allows you to use the old class name. It's the same trick Joomla! uses to let you use its legacy class names, such as `JFactory`, even though they got namespaced and renamed. This class alias will be removed in version 3.0. This should give you enough time to update your template overrides.

> *IMPORTANT*! Version 2.0.0 does not include the class alias. Therefore your SocialLogin buttons will disappear unless you either update to 2.0.1 or change your template overrides.