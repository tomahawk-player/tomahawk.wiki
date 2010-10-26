Here's how you can get the XMPP Bot set up.

The XMPP Bot provides a simple, quick, and text-based interface for easily testing out InfoSystem code. (Developers: Adding new InfoSystem queries into it should be relatively straightforward -- see the existing code and below.)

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

Developer Information:

Connect to the info and finished (optional) slots in InfoSystem. You can use the unique caller string (make sure it's unique!) to filter out unwanted data; or you may wish to consume all data regardless of who requested it (which is why all consumers get all info instead of using a signal mapper or the like).

Each time info is emitted, the original input is sent back to you, as well as the output and any custom data. The custom data allows you to send arbitrary data that you may need in your handling slot. The needs of the input and output are defined by the plugin -- check plugin documentation/source for information as to what is required and what is returned.

You can also request many pieces of information at once via the infoMap, and will get info() emitted for each piece of information.

Note that finished() is called whenever the InfoSystem's count of unreplied-to info requests reaches zero for the named object. If you're constantly requesting information, you may get finished() multiple times.