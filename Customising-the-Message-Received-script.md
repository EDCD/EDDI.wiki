Now that the "Message Received" event contains everything that is needed for full customisation, the "Message Received" script defaults to playing all NPC comms except those from the station.

This page discusses customisation options. The new options for customisation are `event.channel` and `event.source`. As before, EDDI supplies `event.player` which is true if the message comes from a human player.

The default script is:
```
{_ Context }
{SetState('eddi_context_last_subject', 'message')}
{SetState('eddi_context_last_action', 'receive')}
{SetState('eddi_context_message_name', event.from)}
{SetState('eddi_context_message_content', event.message)}

{if event.player = true:
    {if event.message = "o7":
        {event.from} salutes
        {if event.channel = "player":
            you
        }.
    |else:
        Message received from {event.source} {event.from}.  Message reads: {event.message}.
    }
|elif event.source != "Station":
    Message received from {event.source} {event.from}.  Message reads: {event.message}.
}
```

NPC speech is denoted by `event.player` being false, so to get rid of all NPC speech, use:
```
{_ Context }
{SetState('eddi_context_last_subject', 'message')}
{SetState('eddi_context_last_action', 'receive')}
{SetState('eddi_context_message_name', event.from)}
{SetState('eddi_context_message_content', event.message)}

{if event.player = true:
    {if event.message = "o7":
        {event.from} salutes
        {if event.channel = "player":
            you
        }.
    |else:
        Message received from {event.source} {event.from}.  Message reads: {event.message}.
    }
}
```

You may wish to keep only certain classes of NPC speech. Suppose it is "Cargo hunter" and "Passenger hunter", which are the two mission-relevant classes at the time of writing. For that, create an array of classes to test against `event.source`:

```
{_ Context }
{SetState('eddi_context_last_subject', 'message')}
{SetState('eddi_context_last_action', 'receive')}
{SetState('eddi_context_message_name', event.from)}
{SetState('eddi_context_message_content', event.message)}

{set NPCsToSpeak to ["Cargo hunter", "Passenger hunter"]}

{if event.player = true:
    {if event.message = "o7":
        {event.from} salutes
        {if event.channel = "player":
            you
        }.
    |else:
        Message received from {event.source} {event.from}.  Message reads: {event.message}.
    }
|elif find(NPCsToSpeak, event.source) > -1:
    Message received from {event.source} {event.from}.  Message reads: {event.message}.
}
```

`event.channel` describes _the communication channel used for the transmission_ and is one of:

* wing
* squadron
* local
* voicechat
* friend
* player
* npc
* starsystem

`event.source` describes _the sender_ and at the time of writing is one of:

* Ambushed pilot
* Bounty hunter
* Bounty hunter
* Capital ship
* Cargo hunter
* Civilian pilot
* Civilian pilot
* Commander
* Cruise liner
* Escort
* Exploration convoy
* Hitman
* Messenger
* Military
* Miner
* NPC
* Passenger hunter
* Passenger liner
* Pirate
* Police
* Propagandist
* Protester
* Refugee
* Rival power's agent
* Search and rescue
* Starship One
* Station
* Squadron mate
* Wedding convoy
* Wing mate