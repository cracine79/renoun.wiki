```
{
    users: {
        1: {
            id: 1,
            email: "joeperry@aerosmith.com",
            passwordDigest: "aghal15ab97ualjb3298GASJLJG9"
        },

        2: {
            id: 2,
            username: "davegrohl@foonirv.com",
            passwordDigest: "sldjgha;289abn2309ut213anv93"
        },

         2: {
            id: 3,
            username: "paul@youknow.com",
            passwordDigest: "sldjgha;afaa323315555"
        },
    },


    instruments: {
        1: {
            id: 1,
            itemName: "blue_stratocaster",
            condition: "fair",
            price: 500,
            description: "Well used 2000 MIM stratocaster. Middle pickup has been replaced by reverse wound GFS pickup",
            brand: "Fender",
            model: "Stratocaster",
            sellerId: 1,
            category: "guitar"
        },


         2: {
            id: 2,
            itemName: "classic_les_paul",
            condition: "excellent",
            price: 1800,
            description: "1984 Les Paul, all original parts, small chip at back as seen in pictures",
            brand: "Gibson",
            model: "Les Paul",
            sellerId: 3,
            category: "guitar"
        }

    }


    cartItems: {
        1: {
            id: 1,
            buyerId: 2,
            instrumentId: 1,
            count: 1
        },
    
        2: {
            id: 2,
            buyerId: 3,
            instrumentsId: 2,
            count: 1
        }
    }


    watches: {
        1: {
            id: 1,
            watcherId: 2,
            instrumentId: 1
        },

        2: {
            id: 2,
            watcherId: 3,
            instrumentId: 1
        }
    }
    

    sellerReviews: {
        1: {
            id: 1,
            sellerId: 2,
            reviewerId: 3,
            body: "Seller was prompt and delivered instrument on time and as described.  Was even in tune, perfectly intonated, and strings are new D'Addarios 10s!"
        },


        2: {
            id: 2,
            sellerId: 1,
            reviewerId: 2,
            body: "Guitar sounds great.  Case reeks of cigarettes and whiskey.  I would have paid extra if I'd known that ahead of time."
        }
    }


}


instrumentReviews: {
        1: {
            id: 1,
            instrumentId: 1,
            reviewerId: 3,
            body: "This thing rocks hard.  If you don't want to rock hard, definitely don't buy it"
        },

        1: {
            id: 2,
            instrumentId: 2,
            reviewerId: 1,
            body: "I'd sell my children to be able to have one of these!"
        }
```