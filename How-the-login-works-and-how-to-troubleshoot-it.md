## How to troubleshoot login errors

First, please read this page in its entirety, from top to bottom. Afterwards, please read this troubleshooting section withotu skipping anything unless you are explicitly asked to do so. These instructions are important. If you file an issue without explicitly stating all the steps you've followed to troubleshoot your login issue you will not receive a reply.

### Basic checks

**Have you enabled the "System - Akeeba Social Login" plugin**? If it's not published then Social Login does not load. It's as simple as that.

**Have you enabled AND configured one or more Social Login plugins**? These plugins implement the integration with each respective social network. If you have not enabled AND configured them they will not even render a "Login with ..." button!

**Has the "System - Akeeba Social Login" and ALL of the activated Social Login plugins their Access set to Public?** If not, that's your problem. Set the access to Public. If you do not understand why you should get more experience with Joomla before trying to do anything else. Hint: Public access means that the plugin loads before and after any user logs in. Since these plugins control login they need to be loaded before (to show the login buttons and handle the background information exchange with the social network) and after (to handle linking and unlinking the Joomla user profile with the social network profile).

**Have you created an application at the social network per the documentation instructions**? The social network "application" is how Social Login talks to the social network. If you have not created one it will just not work. This is not a bug or an unnecessary hoop, it's how social networks work. To put it simply, you need both a driver and a car to be driven to a destination. The application is the car, Social Login is the driver, the social network is the destination.

**Is your social network application still "in development" or otherwise not made public**? In this case you will probably only be able to log in with the social network account that owns the application. Everyone else will most likely receive an error message. This is not a bug in our software, it's how social networks work.

**Do you get redirected to the social network and back to your site without an error from the social network itself**? If not, there's a problem with your site or host. We can't help with that, sorry.

**Did you authorize the social network to send information to your site***? If you didn't you basically told the social network to decline the social network login request. In this case you are of course not logged into your site. Yes, it's obvious but you'd be amazed at the number of people who reported that as a bug. Simply put, if you refuse to show your ID at the entrance to the bar you will not be allowed access. Duh!

**Do you have a user already linked with this social media profile?** If you do, it's a bug or something's broken with Joomla!. Contact us. If you do not have an explicitly linked user, keep reading. An explicitly linked user means that you logged into Joomla using your username and password, edited your user profile and chose to link your profile with the social network. This creates a unique link between the social network profile and your Joomla! user account.

If you got an error during the linking process and you've already checked everything described above there are two explanations, none of which you can easily check. Either the social network failed to send you the user's email address or it reports that email address as not verified. In the former case, well, it's a bug or limitation in the social network. Most likely they applied some kind of policy which requires you to _do something_ to get access to the user's email address. We can't tell you what this "something" is. Get in contact with the social network and ask them. In the latter case, Social Login correctly does not allow the user to log in. Please read "Why require verified emails for non-linked account login" on this page to better understand this issue.

If, however, you were NOT trying to link an existing, logged in user, **check if you have a user with the EXACT same email address that you use as your primary email address on the social network**. Please note that variations such as foobar@example.com, foo.bar@example.com and foo+bar@example.com are considered different email addresses.

If you do not have a matching user, you are trying to create a new user. Go to "Trying to create a new user".

If you do have a matching user, go to "Trying to log in a non-linked user".

### Trying to log in a non-linked user

**Have you enabled the "Allow social login to non-linked accounts" option in the respective Social Login plugin**? Please remember to check the Social Login plugin for the social network you are trying to log in with! If you have enabled this option (default) Social Login will NOT allow you to log in. Go to Plugins, edit the Social Login plugin and set "Allow social login to non-linked accounts" to Yes.

**Are you using Facebook?** If you do, please note that you must publish your Facebook application and ask Facebook to review it. Only after the review is complete AND Facebook grants you access to a user's Verified information will you be able to log in non-linked users. See the caveat explanation further down this page, as well as "Why require verified emails for non-linked account login" to better understand this issue.

**Is the user blocked or not yet activated?** If it is you were already told so. Unblock and activate the user. Please remember that whenever you try to reset your password Joomla automatically deactivates the user. And no, Social Login NEVER, EVER deactivates or blocks users.

If you're still here, there are two explanations, none of which you can easily check. Either the social network failed to send you the user's email address or it reports that email address as not verified.

In the former case, well, it's a bug or limitation in the social network. Most likely they applied some kind of policy which requires you to _do something_ to get access to the user's email address. We can't tell you what this "something" is. Get in contact with the social network and ask them.

In the latter case, Social Login correctly does not allow the user to log in. Please read "Why require verified emails for non-linked account login" on this page to better understand this issue.

### Trying to create a new user

At this point we've established that the social network user profile is not linked to a Joomla user account and there's no Joomla user account with the same email address. Therefore what you expect Social Login to do is create a new Joomla! user account. If this is not your expectation you need to rethink what you're trying to do.

**Have you enabled the "Create new user accounts" option in the respective Social Login plugin**? Please remember to check the Social Login plugin for the social network you are trying to log in with! If the option is set to No (default) you have told Social Login to NOT create new user accounts. Go to Plugins, edit the Social Login plugin and set "Create new user accounts" to Yes.

**Do you allow Joomla to create new user accounts?** Go to Users, Options in the backend of your site. Check "Allow User Registration". If it's set to No you have disallowed user registration. In this case _only_, **have you enabled the "Ignore Joomla! setting for creating user accounts" option in the respective Social Login plugin**? If it's set to No (default), you have told Social Login to respect Joomla's setting for disallowing user registration. If you want to allow user registration on your site _only_ through Social Login you need to set "Ignore Joomla! setting for creating user accounts" to Yes.

**Did you get an error message telling you user _creation_ failed?** This would be problem with Joomla! itself. The rest of the message would tell you why Joomla failed to create a new user. Go to the Joomla forums or Facebook groups and ask for help about that message. Please don't ask us.

**Did a user account get created but you're not logged in yet?**. This would happen because you've asked Joomla to go through user account activation. Go to Users, Options in the backend of your site. Check "New User Account Activation". If it's set to "User" an email was sent to the user with instructions to activate their account. If it's set to "Administrator" and email was sent to all backend users with "Receive System Email" set to Yes with instructions to verify and activate the user account. If it's set to None the user is already logged in, they are lying to you.

**No email was sent even when it should have (per the paragraph above)**. Emails are sent by Joomla itself, not Social Login. Please check the email settings in your site's Global Configuration. Also note that even if your site can send out emails other factors may prevent delivery of the email, e.g. email rate limits imposed by your hosting provider or the activation email ending up in junk. None of these is a bug in Social Login and we can't help you.

## What happens when you log in with Social Login (executive summary)

Akeeba Social Login lets users use their social media presence to log into your site. Ideally, this means that every existing Joomla user edits their profile and links it to their social media account. This lets Akeeba Social Login store a unique identifier returned by the social network in the user's profile. In the future, when they try to log into your site Akeeba Social Login will compare the unique identifier returned by the social network at login time with the one stored in the database attached to the user's profile, make sure it's identical and log in the user without further ado.

This is the ideal situation. In practice, you'll probably want to allow existing users to log into your site using social media even if they haven't linked their account, as long as their social media account and the Joomla user account share the same email. Or you may want new users who have not create a Joomla account to be able to log into your site, having an account automatically created for them. Akeeba Social Login does give you the options to handle either or both of these use cases. Both features (and their variations) are extensions to the Social Login login workflow.

### Handling login of existing, non-linked users

You can allow users who have not yet linked their social network identity with their Joomla user account to log into Joomla. This is done by selecting the "Allow social login to non-linked accounts" option in the respective Social Login plugin's settings. It generally means that if a user linked to the social media profile the user tried to log in with does not exist on your site we'll try to find a user by the same email address and log them in instead.

### Creating new user accounts

Moreover, if the login failed because a user was not found it lets you create new users using the "Create new user accounts". By default, user account creation is ONLY allowed if you've allowed user registration in Users, Options in the backend of your site. However, you can bypass Joomla's setting for user registration by setting "Ignore Joomla! setting for creating user accounts" to Yes.

When a new user account is created and you've set user verification to Administrator or Self in Users, Options the user will have to be verified on your site. If the setting is set to "Administrator" it requires an administrator of your site to do that; an email to administrators is sent automatically. If the setting is set to "Self" an email is sent to the user with an activation link. If it's set to "None" (user registration disabled BUT you've set "Ignore Joomla! setting for creating user accounts" to Yes so we created an account anyway) no validation is performed. Some plugins allow for the Joomla user validation to be skipped if the social network can guarantee that they have already checked the user's email address.

## What really happens during login and how does that relate to the nonsense error messages you idiots are spitting out?!

The error messages returned by Akeeba Social Login are very generic so that do not divulge much information. This is not laziness or stupidity. It's by design. The less informative the error messages the less you divulge about your login process to an attacker who's trying to exploit social network logins to gain illicit access to your site e.g. by creating a fake account. At the same time it's difficult for you, the site integrator, to know what happened. Hence the long troubleshooting process above. _Making it easier to troubleshoot makes it easier for miscreants to compromise your site. Between convenience and security we choose security: we are a site security company, after all._

To better understand what's going on we'll see what is the workflow when a user tries to log into your site using Social Login. The following discussion applies _for all social networks_. In fact, this workflow is performed by common code in Social Login's system plugin.

### Redirection to the social network for authorization

First, the user clicks on the Social Login button, for example "Login with Facebook".

Social Login asks Joomla to get in touch with the social network (Facebook) using the information you have configured in the respective Social Login plugin on your site. Assuming you have configured the plugin correctly you will be redirected to the social network (Facebook) where you will be asked if you want to allow your site to see your information. If the redirection does not take place you have misconfigured the plugin on your site; you have misconfigured the application on the social network's platform you should have created per our documentation instructions; or your server prevents communication with the social network. None of that is a bug in our software, it's a configuration issue you need to fix.

### Redirection back to your site

At this point you are redirected from the social network's page back to your site. On most social networks this is a redirection to a URL you have configured when creating the application on the social network's platform per our documentation instructions. If you have misconfigured it you might simply get an error before or after accepting to share your social media information with your site. This is not a bug, it's a configuration issue you need to fix.

If you _did not_ authorize the social network to share your information with the site you will get an error message similar to this: "You are not logged into Facebook or you didn't grant permissions for this site to log you in through Facebook". This means that you, the user trying to log in, screwed up. Please don't file a bug report with this error message, it will be closed and locked without a reply for the very obvious reason.

### Retrieval of user information from the social network

If you authorized the social network to share information about you with your site what you get when you're redirected back to your site is not the information itself. The social network sends a "token". That's an alphanumeric code which, by itself, does not divulge any information about the user. This code, along with some information you configured in the respective plugin, are sent to the social network. The social network replies back with information about the user. If the communication does not happen or you have set up something wrong in the plugin you will get an error which says that logging in was not possible. This happens you have misconfigured the plugin on your site; you have misconfigured the application on the social network's platform you should have created per our documentation instructions; or your server prevents communication with the social network. None of that is a bug in our software, it's a configuration issue you need to fix.

Part of the information returned from the social network is a unique user ID. We check Joomla's database (namely, the `#__user_profiles` table) for that code. If the code is found we check the respective user.

If the user is Blocked or has not been activated we print an error message similar to "Your account on this site is disabled or not activated" and that's the end of the login process. This means that you need to go to the backend of your site, click on Users, Manage and find the corresponding user. You need to set Blocked to No and make sure the user is activated. Since this is a problem with your user management, not a bug in our software, please don't file a bug report with this error message; it will be closed and locked without a reply.

If the user is activated but not blocked we log them into Joomla. That's the end of the login process.

If a corresponding user was not found at all we proceed to the next session, "Non-linked account login"

### Non-linked account login

This section applies ONLY if "Allow social login to non-linked accounts" is set to Yes. Otherwise, go to "New account creation".

At this point we have personal information about a social network user which is not linked to a user on our site. Since you have enabled "Allow social login to non-linked accounts" we can try to log in a user with a similar email address if some conditions are met.

First, we make sure that an email address was returned from the social network. If not, we go directly to "Login failure".

Then we check whether the email address is reported as verified from the social network. The criteria for a verified email address varies from one social network to the other. If the social network only allows a user to create an account AFTER verifying their email address (by sending them an email) or phone number (by sending them a text or calling them on the phone) we consider the email address to be verified. If the social network allows creation of accounts WITHOUT verifying the email address used (e.g. Facebook) we expect the social network to tell us if their user did, indeed, verify their email address. If not, we print an error message similar to "You do not have an account on this site that corresponds to this Facebook account" and terminate the login process.

**CAVEAT: FaceBook and application permissions**. Since August 2018 Facebook no longer returns the user's verified email status UNLESS you publish your Facebook application AND you ask Facebook to perform a manual application review. Until they finish the application review and give you permission to access this information non-linked account logins are NOT going to work with Akeeba Social Login. This is not a bug. It's not even a missing feature. It's a security precaution as explained in "Why require verified emails for non-linked account login" below.

Assuming the email is verified, we find the Joomla! user account with this email address. If none is found we go to the "New account creation" section.

If the user account we found is Blocked or has not been activated we print an error message similar to "Your account on this site is disabled or not activated" and that's the end of the login process. This means that you need to go to the backend of your site, click on Users, Manage and find the corresponding user. You need to set Blocked to No and make sure the user is activated. Since this is a problem with your user management, not a bug in our software, please don't file a bug report with this error message, it will be closed and locked without a reply.

Otherwise, we log them into Joomla. That's the end of the login process.

### New account creation

This only applies if the "Create new user accounts" option is set to Yes. If it's set to No we go directly to the "Login failure" section.

First, we check if there is an existing user account with the same email address as the one we got from the social network. If there is, we print an error message similar to "An account with the same username or email address as your Facebook account already exists on this site. Please log in to your account on this site and then link your Facebook account to it. If you do not remember having a user account yet please create a new one first." and terminate the login process.

Then, we check the status of Joomla's User Registration option as set in the Users, Options page in your site's backend. If it's set to "None" and the plugin's "Ignore Joomla! setting for creating user accounts" is set to No we print an error message similar to "You do not have an account on this site that corresponds to this Facebook account" and terminate the login process.

At this point we create a random password and derive a username from the user's full name, as returned by the social network. We then ask Joomla to create a new user account.

If the user's email address is reported as verified by the social network _or_ Joomla's User Registration option is set to None we activate the user and log them in. That's the end of the login process.

If Joomla's User Registration option is set to Self we send the user the Joomla! new user activation email. The user is NOT logged in yet. Moreover, if the Joomla! Users options requires an email to be sent to the administrator about new users we send this email as well. Either way, we tell the user to check their email to activate their user account. This is the end of the login process.

If Joomla's User Registration option is set to Administrator we send an email to all administrators (per Joomla rules, see the Receive System Emails option in users with backend access) asking them to review and activate the user. We tell the user that their user account is under review. This is the end of the login process.

It is possible that Joomla! fails to create the user account. In this case we relay Joomla's error message to the user. If you see an error similar to "Could not create a new user on our site: SOME INFORMATION HERE" it comes from Joomla. Please don't file a bug report with us. The "SOME INFORMATION HERE" is the exact error reported _by Joomla itself_. Ask in the Joomla forums or FaceBook groups for support about it.

### Login failure

If you're here, we've reached a point where logging into the site is impossible and creating a new user account is not an option. The user receives an error message similar to "You do not have an account on this site that corresponds to this Facebook account." and the login process is terminated.

## Why require verified emails for non-linked account login

As you read above, allowing users to log into your site without explicitly linking their social network profile with their Joomla user account is only possible if the social network reports their email address as verified. That is to say, unless the social network provides assurances that they have asked the user to confirm they are in control of the email address they are using on the social network we will NOT allow the user to log in without linking their accounts beforehand.

This is not a bug. This is not laziness. **IT IS A VERY IMPORTANT SECURITY PRECAUTION**.

Email addresses are not difficult to guess or otherwise find out. It's unlikely that everyone has an account on every imaginable social network, let alone with the email address they are using for their Joomla user profile.  Some social networks, Facebook being the usual suspect, allow users to create accounts _without_ verifying their email address _at all_. Therefore it's possible for some miscreant to create a fake social media profile with your email address.

If Social Login did not perform any checks, the miscreant could try to log into the site using this fake social media profile. Once inside, they could change the password and email address associated with the account. If that account gives access to personal or sensitive information the miscreant has effectively hacked you.

This is why Social Login requires a _verified_ email address before logging you in. If the address is verified it means that the social network has sent an email message with a secret code to that email address and the person in control of the address has read the message and entered the code in the social network. This verifies that the owner of the account is also in control of the email address. This is something a fake account can NOT do.

It should go without saying, but that's also why Social Login does not and will not give you an option to bypass that check. Bypassing that check opens a massive backdoor to your site with legal implications. Yes, _legal_ implications! If a miscreant got access to someone else'saccount, even without doing anything else, you're in violation of the EU GDPR. Since you've done absolutely nothing to prevent it you're liable for a fine up to 4% of your yearly income or 20 million Euros, whichever is _higher_. So, clearly, such an option would be a **BAD** idea and that's why we will never, ever, EVER consider it. If you really want to shoot your own feet you're welcome to fork and edit our code but be warned in no uncertain terms that this is reckless, negligent and completely inadvisable. We will NOT help you do it.

