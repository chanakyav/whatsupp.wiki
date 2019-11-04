# Sample State

```js
{
    entities: {
        user: {
            3: {
                id: 3,
                phoneNumber: "8374610322",
                email: "chanakyav@apple.com"
            }
        },
        contacts: {
            1: {
                id: 1,
                phoneNumber: "8374610324",
                email: "nicki@gmail.com"
            },
            8: {
                id: 8,
                phoneNumber: "8374610327",
                email: "alissa@appacademy.io"
            },
            17: {
                id: 17,
                phoneNumber: "8374610341",
                email: "bob@appacademy.io"
            }
        },
        chats: {
            2: {
                roomId: 2,
                messageIds: [2, 12]  
            },
            4: {
                roomId: 4,
                messages: [11, 20, 110, 122]
            }
        },
        messages: {
            1: {
                messageId: 1,
                chatId: 2,
                body: "hey"
            },
            12: {
                messageID: 12,
                chatId: 2,
                body: "whatsupp"
            },
            11: {
                messageId: 11,
                chatId: 4,
                body: "how is goin "
            },
            20: {
                messageID: 20,
                chatId: 4,
                body: "pretty good"
            },
            110: {
                messageId: 110,
                chatId: 4,
                body: "where are you"
            },
            122: {
                messageID: 122,
                chatId: 4,
                body: "downtown"
            }
        }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect phone number/ password combination"]
    },
    session: {
        currentUserId: 3
    }
}
```