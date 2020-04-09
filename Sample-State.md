```
{
     entities: {
        users: {
            1: {
                id: 1,
                username: "Martha Graham",
                bookshelfIds: [1, 2, 3],
                reviewIds: [1, 2]
            }
            2: {
                id: 2,
                username: "Bill T. Jones",
                bookshelfIds: [1, 2, 3],
                reviewIds: [3]
            }
        },
        books: {
            1: {
                id: 1,
                title: "Jane Eyre",
                author: "Chartoller Brontë",
                genre: "Novel",
                date: "October 16, 1847",
                overview: "As an orphaned child, Jane Eyre (Mia Wasikowska) is 
                first cruelly abused by her aunt. Though she meets with further 
                abuse, she receives an education, and eventually takes a job as 
                a governess at the estate of Edward Rochester"
            }
            2: {
                id: 2,
                title: "End of Watch",
                author: "Stephen King",
                genre: "Crime Novel",
                date: "June 7, 2016",
                overview: " Bill Hodges and his friends are in a battle against 
                death and disbelief. With the aid of an experimental drug, 
                Mercedes Killer Brady Hartsfield has gained the ability to inhabit
                 the minds and bodies of his doctor and the hospital librarian."

            }
        },
        bookshelves: {
            1: {
                id: 1,
                shelfName: "Read",
                userId: 1,
                bookId: 1
            }
            2: {
                id: 2,
                shelfName: "Want to Read",
                userId: 1,
                bookIds: [2]
            }
            3: {
                id: 3,
                shelfName: "Currently Reading",
                userId: 2,
                bookIds: [2, 3]
            }
        },
        reviews: {
            1: {
                id: 1,
                reviewerId: 1,
                bookId: 2,
                rating: 4.08,
                description: "I will miss the characters, great book!"
            },
        }
    },
     ui: {
        loading: true/false
    },
    errors: {
        login: ["Invalid Username or Password"],
        forms: ["Can't leave a blank body for a review", Can't add a shelf without a name]   
     },
    session: { currentUserId: 7 }
}
