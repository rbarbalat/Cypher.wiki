# Cypher Redux Store Shape

```
store : {
    session: {
        user: [User's Info]
    },
    teams: {
        allTeams: [All Teams Info],
        singleTeam: [Single Team Info],
    },
    channels: {
        allChannels: [All Channels Info]
    },
    directMessages: {
        allDirectMessagesRecipients: [All Direct Message Recipients]
    }
    currentFeed: {
        currentFeed: [Direct Message Info and Feed or Channel Info and Feed]
    },
    thread: {
        currentReplies: [Replies/Messages]
    }
}
```