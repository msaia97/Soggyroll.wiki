``` javascript... {
    entities:{
        users: {
            1: {
                id: 1,
                username: "pirate_king"
            },
            2: {
                id: 2,
                username: "baka_man"
            },
            3: {
                id: 3,
                username: "kiku"
            }
        },
        shows: {
            1: {
                id: 1,
                title: "One_Piece",
                description: "A boy eats a special fruit that gives him powers and he travels the seas to find the ultimate treasure, the one piece"
            },
            2: {
                id: 2,
                title: "Naruto",
                description: "A ninja and his adventures to become Hokage"
            },
            3: {
                id: 3,
                title: "Attack_on_Titan",
                description: "In a world where titans roam the land eating anyone that comes in their path"
            }
        }
        episodes: {
            11: {
                id: 11,
                title: "Episode_5",
                description: "Summary of episode"
            },
            15: {
                id: 15,
                title: "Episode_9",
                description: "Summary of episode"
            },
        }
    },
    ui: {
        loading: true/false,
        modal: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        queue: ["Must be logged in to queue"]
    },
  session: { currentUserId: 3 }
}```