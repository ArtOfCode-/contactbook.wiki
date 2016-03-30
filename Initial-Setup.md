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