# Cypher Redux Store Shape

```
store : {
    session: {
        user: [User's Info]
    },
    teams: {
        allTeams: [All Teams User Joined Info],
        singleTeam: [Single Team Info],
        everyTeam: [Every Team That Exists Info],
        allMembers: [All Members of current team]
    },
    channels: {
        allChannels: [All Channels Info],
        singleChannel: [Current Channel Info],
        liveChats: [Live Chats for Current Channel],
        everyChannel: [Every Channel That Exists Info]
    },
    directMessages: {
        partners: [All Direct Message Recipients],
        directMessages: [All Direct Messages with Current Partner],
        currentPartner: [Info About Current DM partner]
    }
    currentFeed: {
        currentFeed: [Channel Info and Feed]
    },
    thread: {
        currentReplies: [Replies/Messages]
    }
}
```