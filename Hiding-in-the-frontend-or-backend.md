Ever since version 4.8.2 released in late June 2024, all SocialLogin plugins allow you to choose whether to show them only in the frontend of your site, only in the backend of your site, or in both frontend and backend (default). You can change that by editing the corresponding plugin in the `sociallogin` group and changing its “Login buttons can be shown in” option.

## Use cases

This feature is was introduced with the intent of supporting special uses cases where social login is only desirable on only one side of the site. It is **NOT** a security feature, as you can read further down below. We'll explain some use cases to help you understand why this feature exists.

**Sites without a frontend login**. Many company presentation, news, portal etc sites do not have or need a frontend login. No users should be created, nor do any users need to log into the frontend of the site. The site is fully managed through the backend. If your organisation has a Microsoft 365 Business or G Suite subscription it makes sense that you'd want to use SocialLogin to allow your backend users to log in using their existing Microsoft or Google accounts respectively. At the same time, you know that you cannot completely hide Joomla's login page; e.g. accessing the `index.php?option=com_users` URL on most sites will show the Users component's login page. You don't want the SocialLogin buttons to appear there, confusing anyone who landed there for whatever odd reason. Hence the need to only show the SocialLogin buttons in the backend of the site.

**Personalised sites** such as forums, community hubs, e-commerce sites, etc. The goal of using SocialLogin with these sites is to reduce the friction of account creation. Instead of having users go through the multi-step Joomla process of registering a user account you can use SocialLogin. At the same time, the small handful of users with backend access is either using password login protected by Multi-factor Authentication, or login with passkeys. You only want to show SocialLogin buttons in the frontend for the benefit of your visitors, but not in the backend login where they are irrelevant and possibly confusing. Hence the need to only show the SocialLogin buttons in the frontend of the site.

## Potential for user lockout

If your site has both frontend and backend login pages, you have users who can access both the frontend and backend, and these users' only login method (or, at least, the only method _they have noted down_) is through SocialLogin then changing the SocialLogin method to only frontend or only backend will lock these users out of the other side of your site.

For example, let's say that you have an Administrator user who only logs into your site with Login with GitHub. If you edit the “Akeeba Social Login - GitHub integration” plugin and set “Login buttons can be shown in” to Frontend then this Administrator user will NOT be able to log into the backend of your site.

Think very hard whether you have a use case like this. If this is the case, you either need to get these users to set up an alternative login method (login with passkeys is the most secure method), or refrain from using the “Login buttons can be shown in” feature in your SocialLogin plugins.

## Joomla's Shared Sessions and this feature

If you have enabled Joomla's Shared Sessions feature in its Global Configuration page then the “Login buttons can be shown in” feature in your SocialLogin plugins is largely irrelevant.

When Shared Sessions is enabled, users who have login access to both the frontend and the backend of your site will be logged into _both_ the frontend _and_ the backend of the site _simultaneously_ when they log into either side of your site.

For example, let's say that you have a Manager user who logs into your site with Login with Facebook. Let's also say that you have edited the “Akeeba Social Login - Facebook integration” plugin, setting its “Login buttons can be shown in” option to Frontend. This Manager user can go to the frontend of your site, log in with Facebook, then go to `/administrator`… and they are already logged into the backend of the site – even though you are not showing the Login with Facebook button in the backend login page.

This is neither a bug, nor something which can be addressed in any way. It is the way Joomla's Shared Sessions feature is designed to work. It does exactly the same thing with any login method e.g. password login, login with passkey, etc. If you do not want this behaviour you will have to disabled the Shared Sessions feature in Joomla's Global Configuration.

## Why it's NOT a security- or privacy-relevant feature

Hiding the login buttons from the frontend or backend of your site _is NOT_ a security- or privacy-relevant feature. It's merely a preference. We will explain why below.

### Security

The third party services SocialLogin integrates with are more secure than Joomla! when it comes to logging a user in. Some of these services can be configured to not even allow password authentication (e.g. Microsoft accounts), always using a form of very strong authentication such as dedicated smartphone applications, or passkeys. Those which do allow password authentication have additional login protections ranging from standard Multi-factor Authentication methods (authenticator code, code by email / text, code in an application, push notifications in an application, passkeys, …) to more sophisticated account protection methods e.g. additional verification based on geographic, browser, or behavioural signals. Therefore, they at least equal and usually surpass the protection offered by Joomla! itself when it comes to fraudulent login prevention.

The link between a third party service SocialLogin integrates with and your site is very secure as well. It is based on OAuth2 which implements a three party verification scheme. The remote end verifies that your site's request is legitimate, then verifies that the user's login is legitimate, then asks the user for explicit consent, then your site verifies the request received from the user's browser with the remote end. All this happens over encrypted web traffic (HTTPS) with full validation of the TLS certificates of your site and the remote end by the other end, and the user's browser. The result is NOT a personal identifier itself; it is a temporary, short-lived token used by your site to retrieve the user's identity information from the remote end. This identity information is compared with the identity information which was stored when the user first linked the third party service with SocialLogin. Only then the user is logged in. This is a very strong form of identity verification, far surpassing what password login can possibly do.

All that means that logging into your site with SocialLogin is _far more secure_ than password authentication in Joomla!, and at the same security level as logging into your site with a passkey.

Therefore, there is no security reason for disabling SocialLogin plugins from the backend login page.

### Privacy

There is a common misconception about the privacy of social login buttons, typically stemming from the fact that most other developers cheap out and use privacy-invasive JavaScript to implement similar features. Not us!

When SocialLogin displays the login buttons there is _no communication whatsoever_ with the remote service. Not from the frontend of your site (browser), not from the backend of your site (server). The login buttons **ARE NOT** implemented in JavaScript using the third party's privacy-invasive libraries. They are simple HTML links styled as buttons. Even the icons are stored on your own server for maximum privacy. Information is exchanged with the remote end only when one of these buttons is linked. This is far harder for us to do than just chucking a piece of JavaScript onto the page, but we're here to do things the right way, not the easy way. Therefore, merely displaying the login buttons does not have any effect on your privacy.

When you are logging into your site with SocialLogin the remote end _does NOT_ know if it's a frontend or backend login. You are logging your user account kept with that remote provider into a specific API application the site has created with this provider using a specific URL which essentially only divulges the domain name of the site (which the remote end already knows, as it is part of the API application information). That's all the information the remote end needs and does receive. If you are not happy even with this minimal amount of information, you shouldn't be using SocialLogin at all.

Therefore, there is no privacy reason for disabling SocialLogin plugins from the backend login page.