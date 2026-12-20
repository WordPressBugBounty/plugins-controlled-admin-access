=== Controlled Admin Access ===
Contributors: waseem_senjer, wprubyplugins
Donate link: https://wpruby.com/plugin/controlled-admin-access-pro/?utm_source=caa-lite&utm_medium=donatelink&utm_campaign=freetopro
Tags: admin access, temporary access, restrict admin, access manager, user role
Requires at least: 5.0
Tested up to: 7.2
Stable tag: 3.0.0
Requires PHP: 7.0
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html

Give developers and support agents temporary, limited admin access. Hide admin pages, set an expiry date and disable the account when the job is done.

== Description ==

Developers, designers and support agents often ask for admin access to fix something on your site. Controlled Admin Access lets you create an administrator account that can only reach the admin pages you choose, for as long as you choose. When the work is done, disable the account and keep it for next time.

= Features =

* **Menu filter:** choose which admin menu pages and sub pages the account can't use. They are hidden from the menu and blocked if the user opens the page directly.
* **Expiration time:** set when the account expires. After that it can no longer log in to the dashboard. You can extend or change the expiry at any time.
* **Hide the admin bar** for the restricted account, on the front end and in the dashboard.
* **Disable and re-enable access:** block the account from logging in while keeping its details, so you can turn it back on later.
* **Redirect after login** to the page the user needs to work on.
* A modern admin screen with confirmation before deleting or resetting accounts, keyboard and screen reader support, and a layout that works on tablets and phones.

= Need more? Controlled Admin Access Pro =

[Controlled Admin Access Pro](https://wpruby.com/plugin/controlled-admin-access-pro/?utm_source=caa-lite&utm_medium=readme&utm_campaign=freetopro&utm_content=pro) adds:

* **Plugin settings tabs:** give access to a plugin's settings but hide specific tabs, for example WooCommerce settings without the Payments tab. Supports WooCommerce, Easy Digital Downloads and BuddyPress.
* **Password-free login:** send the user a secure login link instead of a password, and optionally turn off password login and password resets for restricted accounts.
* **Activity log:** see what restricted admins did, across more than 20 actions such as activating or deleting plugins, switching themes, exporting data, publishing or deleting posts and uploading files.
* **Remote logout:** sign a restricted admin out of every device at once.

= Links =

* [Upgrade to Pro](https://wpruby.com/plugin/controlled-admin-access-pro/?utm_source=caa-lite&utm_medium=readme&utm_campaign=freetopro "Upgrade to Controlled Admin Access Pro")
* [Documentation](https://wpruby.com/knowledgebase_category/controlled-admin-access-pro/?utm_source=caa-lite&utm_medium=readme&utm_campaign=freetopro "Documentation")

For help with the free version, open a thread in the support forum here on WordPress.org.

== Installation ==

1. Upload the `controlled-admin-access` folder to the `/wp-content/plugins/` directory, or install it from Plugins → Add New.
2. Activate the plugin through the 'Plugins' menu in WordPress.
3. In the dashboard, go to `Users` → `Controlled Admin Access` and create your first restricted administrator.

== Screenshots ==

1. Add User Page
2. Manage Users Page
3. Settings Page

== Frequently Asked Questions ==

= Who is this plugin for? =

Site owners who need to give someone else admin access for a limited job, such as a developer fixing a bug, a designer changing the theme or a plugin's support agent, without handing over the whole site.

= What can a restricted administrator not do? =

They can't open the admin pages you restricted. Restricted pages are hidden from the menu and blocked if the user goes to the URL directly.

= What happens when the account expires? =

The account can no longer log in to the dashboard. Its details are kept, so you can extend the expiry and let the same user back in.

= Is the account deleted when I disable it? =

No. Disabling blocks the login but keeps the account, so you can enable it again later.

= Can I see what the restricted administrator did? =

With Pro. The activity log records more than 20 types of action, including plugin and theme changes, exports, published or deleted posts and file uploads.

= Can the user log in without a password? =

With Pro. You can send a secure login link instead of a password, and turn off password login for restricted accounts.

== Changelog ==

= 3.0.0 =
* Changed: A redesigned admin screen built with Vue 3, with a new administrators table, add and edit dialog and settings page. All existing settings, restrictions and accounts carry over without any changes.
* Added: Confirmation before deleting, resetting or bulk deleting administrators.
* Added: Clear success and error messages for every action, including when a request fails.
* Added: Keyboard and screen reader support for all controls, dialogs and menus.
* Added: Responsive layout for tablets and phones.
* Changed: The admin screen's files are bundled with the plugin and load only on its own page for administrators.
* Fixed: Selecting a dashboard sub page could also restrict its whole parent menu.
* Fixed: "After Login Redirect User To" showed an empty value when no valid option was stored. It now shows Dashboard, which is where users were already redirected.
* Changed: WordPress 5.0 or later is now required.
* Added: WordPress 7.1 compatibility.

= 2.1.3 =
Adding WordPress 7.1 compatibility.

= 2.1.2 =
Adding WordPress 6.9 compatibility.

= 2.1.1 =
Adding WordPress 6.8 compatibility.

= 2.1.0 =
Fixed: Block editing blocked post types.

= 2.0.18 =
Adding WordPress 6.7 compatibility

= 2.0.17 =
Fixed: block access of displaying options.php page, submitting this form was fixed in a previous version (2.0.9).

= 2.0.16 =
Adding WordPress 6.5 compatibility

= 2.0.15 =
Fixed: PHP deprecation warning.

= 2.0.14 =
Adding WordPress 6.4 compatibility

= 2.0.13 =
Adding WordPress 6.3 compatibility

= 2.0.12 =
Fixed: bulk actions for standard admins.

= 2.0.11 =
Adding WordPress 6.2 compatibility

= 2.0.10 =
Removed the legacy admin menu in Users => Controlled Admin Access.

= 2.0.9 =
Fixed: blocking options.php POST requests were preventing other plugins from saving options.

= 2.0.8 =
* Fixed: A migration issue that was causing the updating user process not working.

= 2.0.7 =
* Fixed: parent_file filter was missing a parameter that prevents correct menu filtering.
* Fixed: prefix ajax actions to prevent any collisions.

= 2.0.6 =
* Fixed: Docs link in the plugin's page was incorrect.

= 2.0.5 =
* Added: Prevent restricted admins from editing the plugin's code in the Plugins Editor.

= 2.0.4 =
* Fixed: PHP warning in migrations.

= 2.0.3 =
* Fixed: Restricting main admin when creating a user.

= 2.0.2 =
* Added: A button to reset the user restrictions.

= 2.0.1 =
* Fixed: Unused class declaration has been removed.

= 2.0.0 =
* Complete redesign of the plugin's UI.
* Added: Expiration times: One hour, One Month and One Week.

= 1.5.10 =
* FIXED: Admin bar was visible for non logged users.

= 1.5.9 =
* ADDED: The admin bar in frontend and admin area is hidden from created users.
* FIXED: some plugins settings pages were not accessibly.

= 1.5.8 =
* FIXED: The plugin should not redirect super admin on login.

= 1.5.7 =
* FIXED: Access to the settings page for an uncontrolled admin user.

= 1.5.6 =
* FIXED: security issues that can grant the created admin uncontrolled access.

= 1.5.5 =
* FIXED: Allow access to customization.

= 1.5.4 =
* FIXED: Editing and Deleting users links were not working.

= 1.5.3 =
* FIXED: Complete sanitizing user inputs in the admin page.

= 1.5.2 =
* FIXED: Sanitizing user inputs in the admin page.

= 1.5.1 =
* ADDED: Add 15 days option to the User Expiry period.

= 1.5.0 =
* FIXED: Add Theme Customize, and Options pages to the not allowed pages.

= 1.4.0 =
* ADDED: Allow access to the Plugins editor.

= 1.3.9 =
* FIXED: If the user does not have access to the Dashboard page, he will be redirected to his profile.
* FIXED: deleting empty CSS and JS files.

= 1.3.8 =
* FIXED: Users with unexpired login were able to login again even after deactivation.

= 1.3.7 =
* FIXED: The Your Profile access  was not saved correctly.

= 1.3.6 =
* FIXED: Redirect to the first accessible page. 404 not found pages were fixed.

= 1.3.5 =
* FIXED: ignore menu items of the customizer to avoid menu duplication.

= 1.3.4 =
* FIXED: empty user password should not be processed when user is being updated

= 1.3.3 =
* FIXED: make activate link green only for the plugin users table

= 1.3.2 =
* FIXED: remove warning message for defining scalar constants for php less than 5.6

= 1.3.1 =
* FIXED: Users were prevented from accessing post type pages.

= 1.3.0 =
* FIXED: Restrict users from editing any other user.

= 1.2.0 =
* ADDED: Redirect the user to the first accessible page after login

= 1.1.1 =
* FIXED: Add backward compatibility for PHP 5.x

= 1.1.0 =
* ADDED: Allow the access to the Plugins page.

= 1.0.6 =
* ADDED: Spanish language translations.

= 1.0.5 =
* FIXED: Users could access the Plugins page by typing the URL in the browser.

= 1.0.4 =
* FIXED: Deactivating users bug.
* FIXED: PHP warning when slecting user roles.

= 1.0.3 =
* FIXED: Users and Plugins prevent access when the user has been edited.
ADDED: Our Blog posts widget.

= 1.0.2 =
* FIXED: Users and Plugins prevent access.
* FIXED: Javascript conflict.
* FIXED: Display the menu items title.


= 1.0.0 =
* Initial Release
