If you're thinking about setting up Contactbook for yourself, for whatever purpose, following this document should guide you through the process.

## Stack
The stack that Contactbook is developed on is as follows.

- Ubuntu 14.04
- Ruby 2.2.1 (`2.2.1p85`)
- Rails 4.2.6
- SQLite 3.8.2

It is likely that Contactbook will run on other versions of many of these dependencies. However, the list above is the official development stack and comprises the supported versions of each application.

## Setup
Assuming that you have all of the above programs installed (if not, you will need to refer to their installation guides), then the following commands should set Contactbook up.

    git clone https://github.com/ArtOfCode-/contactbook
    cd contactbook
    bundle install
    rake db:schema:load

You should now have everything required to run the application. Run:

    rails s

to start the application. You can specify any port or binding that Rails will accept; Contactbook is not specific to one combination.

## Administration
To effectively run the application for multiple clients, it is important to have an administrator account to resolve any issues. Most issues that come up can also be resolved through direct database access; however, using the administration tools provided on-site is less error-prone and much safer for the rest of the data. 

Creating an administrator account should be done by someone who has experience with command-line tools and SQL. To create an administrator account:

- Sign up as usual. Navigate to `http://example.com/sign-up`, where `example.com` is the domain and port that your server is running on. Create an account using the form there.
- Log in to the database. Using a system console in the Contactbook root directory, run `rails dbconsole`. This will give you a database prompt, from which you can run queries.
- Find the account you just created. Run `select id from users where username = '<username>';`, replacing `<username>` with the username you used at signup. This will provide you with the account ID.
- Run `update users set is_admin = 't' where id = <id>;`, replacing `<id>` with the ID you found in the previous step. This upgrades the account identified by that ID to an administrator account.

## Security Setup
**Contactbook is not secure unless you have an SSL certificate!**

To ensure that Contactbook does not leak important private user information, you *must* have a valid, modern SSL certificate that protects *all* connections. You should also ensure that any HTTP connection is *immediately* upgraded to HTTPS.