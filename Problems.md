# Problems

### with [Eclipse](#Eclipse)

This seems to be working...

### with [Maven](#Maven)

I'm new to maven, but it seems to work, so far.

Note: It's easy to make maven projects that don't work with eclipse (such as [github.com/susom/database](https://github.com/susom/database)), so I started this as an eclipse maven project.

### with [MySQL](#MySQL)

I've done what I can, but I can't get a connection to my MySQL database.  
Run the main() method in:  src/main/java/org/myorg/backend/ApiServer.java  
It prints out the database properties in a mysql command-line.  The command line works for me, but the program can't make a connection.

### with [Sessions](#Sessions)

Sessions require authorization and https . My plan is first to create a dummy authorization scheme and get it and https working. Second is to use real authorization from Facebook, Twitter, AOL, LinkedIn, and perhaps others.

## with [Logging](#Logging)

I want to use SLF4J, but I haven't set it up yet. Yet I'm getting SLF4J "Failed to load..." messages... Maybe it's because database uses it?  But I'm not even using that, yet...
