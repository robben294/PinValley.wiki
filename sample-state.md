# Sample State
<pre>
{  
  entities: {  
    pins: {  
      1: {
        id: 1,
        imageUrl: "https://i.pinimg.com/originals/02/78/ae/0278ae472a6c6d7819023f49b7d6535b.jpg",
        authorId: 11,
        website: "",
        title: "sea",
        description: "bed near sea",
      },
      2: {
        id: 2,
        imageUrl: "https://i.pinimg.com/originals/46/03/09/460309e76a418110af8f3c0adb8982f0.jpg",
        authorId: 2,
        website: "",
        title: "red toes",
        description: "",
      },
      3: {
        id: 3,
        imageUrl: "https://i.pinimg.com/originals/24/a1/59/24a1597fb442ef0c15c6657a57504933.jpg",
        authorId: 2,
        website: "",
        title: "NYC",
        description: "",
      },
    },
    boards: {
      1: {
        id: 1,
        boardName: "Vocation",
        authorId: 2,
        followerNumber: 3,
        pinIds: [1,2,4,7,9,10,13],
        description: "collection of great vocation",
      },
      2: {
        id: 2,
        boardName: "Life",
        authorId: 1,
        followerNumber: 3,
        pinIds: [3,4,6,8],
        description: "life shot!",
      },
    users: {
      2: {
        id: 2,
        firstname: "Binjie",
        lastname: "Luo",
        username: "Binjie Luo",
        email: "bjluo@gmail.com"
        authoredPinIds: [1, 3],
        authoredBoardIds: [1],
        followedBoardIds: [2, 3]
      },
      11: {
        id: 11,
        username: "Xi Chen",
        firstname: "Xi",
        lastname: "Chen",
        email: "xchen@gmail.com"
        authoredPinIds: [5, 6],
        authoredBoardIds: [3, 9],
        followedBoardIds: [1]
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    pinForm: ["A image is required to create a Pin", "Pin must be stored in a Board"],
  },
  session: { currentUserId: 25 }
}
</pre>