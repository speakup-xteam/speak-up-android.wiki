NoSQL Schema - MongoDB

### User
```
User = {
    id: String,
    username: String,
    email: String,
    password: String,
    salt: String,
    gender: String,
    dateOfBirth: Date,
    interestedTopics: [String],
    level: Enum [beginner, intermediate, advance],
    point: Number,
    facebook: String,
    google: String
},
```

### Question - Pretest question
```
Question = {
    id: String,
    description: String,
    option: [String],
    answer: Number
},
```

### Topic
```
Topic = {
    id: String,
    name: String,
    description: String,
    picture: String
},
```

### Message
```
Message = {
    sender: userId,
    content: String,
    receiver: userId
}
```

### Comment
```
Comment = {
    user: userId,
    content: String,
    commentedAt: Date
}
```

### Script
```
Script = {
    origin: String,
    translated: String,
}
```

### Conversation
```
Conversation = {
    id: String,
    name: String,
    description: String,
    length: Number,
    prepare: Number,
    participant: [userId],
    topics: [topicId],
    topicName: String,
    createdAt: Date,
    videoUrl: String,
    audioUrl: String,
    messages: [Message],
    rating: float,
    publish: Boolean,
    viewsCount: Number,
    commentCount: Number,
    comments: [Comment],
    scripts: [Script]
}
```

### Sound
```
Sound = {
    symbol: String,
    defaulWord: String,
    videoUrl: String,
    instruction: String,
    practiceWords: [String],
    practiceSentences: [String]
}
```

