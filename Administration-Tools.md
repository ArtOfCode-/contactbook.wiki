This page covers the administration tools available to those with an administrator account. These tools are:

- View all contacts
- View all users
- Site Notices

Links to each of the tools are available on the admin page, which will be linked in the topbar for every administrator. It's located at `/admin`.

## View All Contacts
This tool allows you to view minimal details about each contact in the database. **You will not be able to view PII fields** - these are encrypted with a per-user encryption key, which administrators do not have access to. You are, however, able to view contacts' IDs and owners.

PII fields are provided in the view so that you can verify whether fields are filled or empty, though details will remain encrypted.

## View All Users
This tool is similar to the contacts tool, but allows you to view details of user accounts. **You will not be able to view passwords** - passwords are private information that should never be shared. If a user shares their password with you, encourage them to change it immediately.

You are also able to view users' email addresses. While these are not encrypted because they are needed for fast sign-in, you should still treat them as private, administrator-only information. Users will not appreciate being spammed because you were careless with their email addresses.

## Site Notices
The Site Notices suite allows you to create announcement-style notices that will show on every user's dashboard page (at `/dashboard`, or as the home page for logged-in users). The link from the admin dashboard will take you to a view of all currently active notices, and will also provide you with tools for creating new notices and editing or removing existing notices.