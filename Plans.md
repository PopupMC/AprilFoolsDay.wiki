## ProtocolLib Versioning

* ProtocolLib code can break on version changes but not as bad as if you weren't going through ProtocolLib. Version 1.16 includes some pretty large changes to packets, more-so than normal so it might need to be adapted to 1.16 so it can work on both.
* Also note ProtocolLib for 1.16 is very much in development so I wouldn't suggest using it yet for 1.16 as errors you see may not be from this plugin. Just know that 1.16 server owners may throw a fuss.

## Redundant Code

* There's code laying around that doesn't work, these can be removed, a lot of stuff with ProtocolLib are simply too complicated, failed attempts are laying arund.
* Some code is marked to not appear to be called or used, leave these in as appearing to not be called is a far stretch from never being called. The code should work fine when and if it's called.

## Config

* I want the config to be simple
* I want it to have entries for each kind of effect for example
* Make sure you remove and do not include the resource pack download link anywhere in the plugin or config for legal reasons. However I encourage you to make an entry to allow an admin to put in their own resosurce pack link.

```yml
# Something like this? Just a rough example I came up with

enabled-effects:
  # Client sees all mobs (Not players) as one entity
  # set to false to disable
  single-entity: creeper

  # All the client hears is grass steps for most things
  # Other stuff like water and block breaks sound normal
  single-sounds: grass step

  # The client sees everything as a single world
  single-world: nether

  # The client is offered a resource pack
  resource-pack: <url>
  resource-pack-sha1: <sha1>
   ....
```

That's really about it, the effects are already coded unless you want to expand them or implement other changes.

ProtocolLib can be a headache, if you plan to expand and add new features just be prepared for that but it can be very rewarding if you figure it out.