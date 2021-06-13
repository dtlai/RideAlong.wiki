```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                first_name: "Mickey",
                last_name: "Mouse",
                username: "mmouse",
                email: "mickey@gmail.com"
            }
        },
        posts: {
            1: {
                id: 1,
                title: "Luxurious Tesla Ride for LA to SF",
                start_location: "Los Angeles",
                end_location: "San Francisco",
                trip_date: "07/21/2021, 10:30",
                price: "8.50",
                capacity: "4",
            }        
        },
        ui: {
            loading: true/false,
            modal: true/false
            },
        errors: {
            login: ["Incorrect username and/or password"],
            signup: ["Email is already taken"]
            },
        session: { id: 25 }
    }
}
