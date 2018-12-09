{
  entities: {
    questions: {
      1: {
        id: 1,
        title: "How do I print Hello World to the console in Ruby?"
        body: "I tried using console.log and it didn't work.",
        authorId: 3
      },
      2: {
        id: 2,
        title: "Should I learn Ruby or JavaScript?"
        body: "I know Java, so I think I'd be great with JavaScript.",
        authorId: 1
      },
      3: {
        id: 3,
        title: "What's going on with Tumblr right now?"
        body: "I heard something crazy's happening next week.",
        authorId: 22
      }
    },

    users: {
      7: {
        id: 7,
        username: "pyao7",
        email: "py@aa.com",
        authoredQuestions: [13, 28],
        votedAnswers: [14, 1, 2]
      },
      
      12: {
        id: 12,
        username: "argerror",
        email: "argerror@gmail.com",
        authoredQuestions: [1, 3, 4],
        votedAnswers: [2, 5]
      }
    },
    
    answers: {
      1: {
        id: 1,
        authorId: 1,
        questionId: 1,
        answer: "console.log it!",
        totalScore: -3
      },

      5: {
        id: 5,
        authorId: 12,
        questionId: 2,
        answer: "Ruby, nobody programs in JavaScript.",
        totalScore: 2
      }
    },

    votes: {
      4: {
        id: 4,
        userId: 12,
        answerId: 5,
        value: -1
      },

      9: {
        id: 9,
        userId: 12,
        answerId: 14,
        value: 0
      }
    }

  },

  ui: {
    loading: true/false
  },

  errors: {
    login: ["Incorrect username or password"],
    signup: ["Username is taken", "Email is taken"],
    questionForm: ["Question must have a title and body"],
    answerForm: ["Answer must have a body"]
  },

  session: {
    currentUserId: 1
  }
}