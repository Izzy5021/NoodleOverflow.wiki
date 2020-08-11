```{
    entities: {
        questions: {
            1: {
                id: 1,
                    body: "What is a thunk?",
                        authorId: 11
      },
            2: {
                id: 2,
                    body: "toUpperCase() in ruby?",
                        authorId: 25
      }, 
        }, 
        responses: {
            1: {
                id: 1,
                    body: "Ruby has implicit returns.",
                        authorId: 11
      },
            2: {
                id: 2,
                    body: "Javascript needs explicit return statements.",
                        authorId: 25
      },
        },
        upvote: {
            1: {
                id: 1,
                        userId: 76,
                        authorId: 83,
                        postId: 92
      },
            2: {
                id: 1,
                        userId: 11,
                        authorId: 33,
                        postId: 55
      },
        },
        downvote: {
            1: {
                id: 1,
                    userId: 54,
                        authorId: 22,
                            postId: 44
      },
            2: {
                id: 1,
                    userId: 11,
                        authorId: 83,
                            postId: 19
      },
        },
        users: {
            28: {
                id: 28,
                    username: "Jesus Shuttlesworth",
                        questionIds: [1, 3],
                        responsesIds: [1,88,121,5654,77888,4444],
                        upvoteIds: [1,54,56,77],
                        downvoteIds: [1]      
      },
            33: {
                id: 33,
                     username: "Maximus_Aurelius",
                        questionIds: [1, 3],
                        responsesIds: [1, 88, 121, 23,6655,3333],
                        upvoteIds: [1, 5334, 323232, 115432],
                        downvoteIds: [1,34,,67,976756,75]     
      },
        },
    },
    ui: {
        loading: true / false
    },
    errors: {
        login: ["Incorrect username/password combination"],
            questionForm: ["question body cannot be blank"],
            responseForm: ["response body cannot be blank"]
  },
    session: { currentUserId: 99 }
}