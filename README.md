# CMS-Lab

CMS Lab 01: WordPress Core Setup

Welcome to the "Content Management Systems" repository. This lab documents the transition from a blank server to a fully functional WordPress installation on a local machine.

 Quick Stats:
 Category | Technology
| **Server Stack** | XAMPP (Apache, MySQL, PHP) |
| **CMS Platform** | WordPress 6.x |
| **Database** | MySQL (phpMyAdmin) |
| **Lab Status** | ✅ Phase 1 Complete |

 Environment Configuration

 1. Server Initialization
* "Software:" XAMPP for Windows.
* "Action:"  Started Apache and MySQL services via the XAMPP Control Panel.
* Testing:"  Verified `http://localhost/` is accessible.

2. Filesystem Setup
* "Directory:"  `C:\xampp\htdocs\wordpress`
* "Action:"  Downloaded the latest WordPress package from [WordPress.org](https://wordpress.org) and extracted the core files into the `htdocs` directory.

 3. Database Management
* "Tool:"  phpMyAdmin
* "Database Name:"  `cms_lab`
* "User:"  `root` (Default)

 Installation & Tasks

 The Installation Process
1.  Accessed the setup wizard via `http://localhost/wordpress`.
2.  Linked the `cms_lab` database.
3.  Configured the **Site Admin** account (Username: `admin`).

 Lab Assignments Completed
- "Task 1:"  Market Research on CMS (Joomla, Drupal, Shopify, etc.)
- "Task 8:"  Created the first blog entry "My First CMS Post".
- "Task 9:"  Designed a static "About Us" page.
- "Task 10:"  Performed a Live Theme Swap using the WordPress repository.

 Dashboard Summary
The following core components were explored during this session:

> **Posts vs Pages:** Posts are for timely updates (News), while Pages are for timeless information (Contact/Bio).

* Appearance: The hub for UI/UX customization.
* Plugins: The engine room for adding new features without coding.
* Users: Where roles (Administrator, Editor, etc.) are defined.

 Lab Conclusion:
This lab successfully demonstrates the ability to deploy a local CMS instance. We have established a workflow that allows for rapid website prototyping and content
