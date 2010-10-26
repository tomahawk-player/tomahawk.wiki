Here's how you can get the XMPP Bot set up.

The XMPP Bot provides a simple, quick, and text-based interface for easily testing out InfoSystem code. (Developers: Adding new InfoSystem queries into it should be relatively straightforward -- see the existing code.)

Simply give the name of a metadata information that the bot understands to get the result. You can put multiple bits of information separated with "and" ("hotttness and familiarity") to get multiple pieces of info in one message back, though the order will be arbitrary.

The currently understood terms are:
```text
biography
terms
hotttness
familiarity
lyrics
```

The setup:

First, in .config/Tomahawk/Player.conf, add a [xmppBot] section. jid and password are required; server and port are not (it will attempt to use SRV lookups if these are not set).

```text
[xmppBot]
jid=properjid@someserver.net
password=thisIsNotMyPassword
server=optional
port=optional
```

Note that this may not work with Google Talk yet. I noticed in the source that there is some wonky workaround for the main XMPP binding for Tomahawk, and I'm not sure what it's doing -- so I may not have replicated it properly. It should work with all standards-conforming XMPP servers though.