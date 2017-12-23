# Problems

### [MySQL](#MySQL)

**BUG:** I've done what I can, but I can't get a connection to my MySQL database.  
Run the main() method in:  src/main/java/org/myorg/backend/ApiServer.java  
It prints out the database properties in a mysql command-line.  The command line works for me, but the program can't make a connection.

**Shortcoming:** according to the [doc](http://vertx.io/docs/vertx-mysql-postgresql-client/java/#_note_about_stored_procedures) 
"call" and "callWithParams" are not implemented, so it won't work with stored procedures

## [Logging](#Logging)

**BUG?:**  I want to use SLF4J, but I haven't set it up yet. Yet I'm getting SLF4J "Failed to load..." messages... Maybe it's because database uses it?  But I'm not even using that, yet...  Probably this won't be a problem, but I'm curious about why it's happening...

------

### [Eclipse](#Eclipse)

OK: This seems to be working...

### [Maven](#Maven)

OK: I'm new to maven, but it seems to work, so far. ([The documentation is pretty sloppy](http://vertx.io/docs/vertx-mysql-postgresql-client/java/#_in_a_regular_application) about the dependencies (doesn't specify all the groupIds and artifactIds, versions are old, says "mysdql" instead of "mysql"), but I think I've got it working.)

Note: It's easy to make maven projects that don't work with eclipse (such as [github.com/susom/database](https://github.com/susom/database)), so I started this as an eclipse maven project.

**Problem:** I don't understand the "Main-Class" and "Main-Verticle" entries. Don't I want a single Main that launches the verticles?  Or, wouldn't I want to specify all the verticles?  What's the Main-Class for?

### [Sessions](#Sessions)

TBD: Sessions require authorization and https . My plan is first to create a dummy authorization scheme and get it and https working. Second is to use real authorization from Facebook, Twitter, AOL, LinkedIn, and perhaps others.

### [Auth](#Auth)

TBD:  Needs a simple user table to store the session in and whatever info comes back from Facebook, Twitter, etc.