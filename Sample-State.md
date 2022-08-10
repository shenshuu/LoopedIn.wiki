## `Sample State`
```js
{
    entities: {
        users: {
            1: {
                id: 1,
                firstName: "Michael",
                lastName: "Shen",
                title: "student",
                location: "New York, NY",
                about: "a special specimen",
            },
        },
        experiences: {
            1: {
                id: 5,
                userId: 1,
                startDate: 2022/01/01,
                endDate: 2022/08/01,
                position: "Tutor",
                company: "App Academy"
            },
        },
        educations: {
            1: {
                id: 7,
                userId: 1,
                startDate: 2019/01/01,
                endDate: 2024/05/24,
                field: "Actuarial Science",
                school: "Baruch College"
            },
        },
        connections: {
            3: {
                id: 3,
                user1: 1,
                user2: 2,
            },
        },
        posts: {
            1: {
                id: 1,
                body: "foooood",
                userId: 1,
                date: 2022/06/23,
            },
        },
        comments: {
            1: {
                id: 1,
                body: "food is good",
                userId: 1,
            },
        },
        postLikes: {
            1: {
                id: 1, 
                userId: 1, 
                postId: 1,
            },
        },
        commentLikes: {
            1: {
                id: 1, 
                userId: 1, 
                commentId: 1,
            },
        },
        ui: {
            loading: true/false,
            modal: true/false,
        },
        errors: {
            login: ["invalid credentials"],
            profileForm: ["field cannot be blank"],
        },
        session: {currentUserId: 1}
    }
}
```