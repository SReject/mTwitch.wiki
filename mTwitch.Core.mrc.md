# Overview

Contains common elements required by all scripts.

# Functionality
Determines if connection or address is a twitch server.  
Requests all ircv3 message tags supported by Twitch.  
Tracks the state(hosting, sub only, slow, r9k beta) of chat.  
Injects an `RPL_SUPPORT`(005 token) to twitch-server connections defining the network as `twitch.tv` or `group.twitch.tv`  



# Public Identifers
`$mTwitch.has.core`:  
&nbsp;&nbsp;&nbsp;&nbsp;Returns the version of `mTwitch.Core.mrc` installed

`$mTwitch.isServer`:  
&nbsp;&nbsp;&nbsp;&nbsp;Returns `$true` if the active connection is connected to a twitch IRC server  

`$mTwitch.isServer(address)`:  
&nbsp;&nbsp;&nbsp;&nbsp;Returns `$true` if the specified `address` is one of twitch's IRC servers

`$mTwitch.isServer().isGroup`:  
&nbsp;&nbsp;&nbsp;&nbsp;Returns `$true` if the active connection is connected to one of twitch's Group Chat IRC servers

`$mTwitch.isServer(address).isGroup`:  
&nbsp;&nbsp;&nbsp;&nbsp;Returns `$true` if the specified `address` is one of twitch's group IRC servers.  

`$mTwitch.StreamIsHosting(#stream)`:  
&nbsp;&nbsp;&nbsp;&nbsp;Returns the name of the hosted stream if the specified `stream` is hosting someone else's.  

`$mTwitch.ChatIsSubOnly(#stream)`:  
&nbsp;&nbsp;&nbsp;&nbsp;Returns `$true` if the specified `#stream`'s chat is in sub-Only mode  

`$mTwitch.ChatIsSlow(#stream)`:  
&nbsp;&nbsp;&nbsp;&nbsp;Returns `$true` if the specified `#stream`'s chat is in slow mode

`$mTwitch.ChatIsSlow(#stream).dur`: 
&nbsp;&nbsp;&nbsp;&nbsp;Returns the slow duration if the specified `#stream`'s chat is in slow mode

`$mTwitch.ChatIsR9K(#stream)`:  
&nbsp;&nbsp;&nbsp;&nbsp;Returns $true if the specified `#stream`'s chat is in R9KBeta mode.
