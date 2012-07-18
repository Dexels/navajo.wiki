I'll reduce the configuration options in server.xml, some are bogus anyway.

So these are fixed from now on:

The server.xml can no longer define it's own root directory. It makes no sense anyway, a file can define that it should be somewhere, but it can only be read when it is defined somewhere else where that file is going to be, so it is replicated anyway.

Also, the 'config' folder has the same problem.

So:

 - adapters
 - config
 - scripts
 - resource

I'm still unsure about 'classes' as it is called 'compiled' in some cases.

