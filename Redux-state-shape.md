store = {
    session: {
        user: {
            id,
            firstName,
            lastName,
            email
        },
    },
    groups: {
        groupId: {
            groupData,
            Organizer: {
                userData of the owner of the group
            },
            Images: [
                array of images uploaded to a group
            ]
        }
    },
    events: {
        eventId: {
            eventData, 
            Group: {
                {Organizerdata}
            },
            Venue: {
                venueData for the venue location
            }
        }
    },
}