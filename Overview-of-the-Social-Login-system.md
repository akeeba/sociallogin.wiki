# The extensions

Akeeba Social Login consists entirely of plugins.

The main extension is the `System - Akeeba Social Login` plugin. This is the brains of the system. It handles rendering of the buttons and all low level tasks.

There are also one or more plugins in the `sociallogin` group. These are the _integrations_. They contain the plumbing required to bridge Joomla! with a social network (e.g. Facebook) or, generally put, a remote login system. Each one of these plugins renders a login, link or unlink button for a specific login system.

At the bare minimum you need to publish the `System - Akeeba Social Login` plugin and one or more `sociallogin` plugins.

# How does it work

By default, the system plugin injects the Social Login buttons into two places, login modules and the user profile edit pages.

**Login buttons** are injected into the login modules, after the end of the rest of their content. These buttons let users login with their social network accounts. Depending on your settings, a new user account may be created if the user tries to log in with a social network account that's not yet linked to any other Joomla! user account. By default only Joomla's `mod_login` gets login buttons appended to it.

**Account link / unlink** buttons are rendered in the Joomla! user profile edit page. These buttons let the user link his Joomla! account to a social media account or, of it's already linked, unlink it. Please note that **ONLY** the profile edit pages of Joomla's `com_users` component get these buttons injected into them. Third party solutions such as Community Builder will NOT get these buttons injected into them.

> **ATTENTION!** We strongly recommend AGAINST using the automatic button injection, especially for the login modules. The automatic button injection is quite dumb, adding buttons at awkward positions unless you are making pretty basic use of the Joomla! built-in login modules. We instead recommend that you [[integrate with template overrides|Integrating with template overrides]].

# Documentation of the extensions

You can find more information on setting up and using the Social Login extensions in the following pages:

* [[The system plugin]]
* [[The Social Login plugins]]
* [[Integrating with template overrides]]
* [[Overriding the output]]