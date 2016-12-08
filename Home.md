# Welcome to the Grantit Consulting Services, LLC wiki!

## This wiki will be used for creating and testing a new database service to house our client information. 

I have created a container with MySQL to house the test database using Docker as the container tool. Within the gcstest database I have created a Client table with some test information that I took from [Mockaroo](http://mockaroo.com). Ray was also interested in a possible website redesign so I also linked to the container [Wordpress](https://wordpress.com/) as an option to create a new website.

1. Created a Docker container that runs MySQL.
2. Created some test data using [Mockaroo](http://mockaroo.com)
    * The website creates fake data that can be used to test the MySQL database.
3. Created a SQL script to create the gcstest database, Clients table, and to import the test data.
4. Put the script into the container and ran it to create the details from step 3.
5. Created the gcstest backups.

