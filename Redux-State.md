# Example Redux State

```javascript
{
   users: {
      1: {
         id: 1,
         email: "demo@aa.io",
         username: "Demo",
         hashedPassword: "string",
         token: "string",
         is_artist: false,
         profile_picture:  "www.url.com",
         public_name: "string",
         banner_image:  "www.url.com",
         created_at: 1/1/2023,
         updated_at: 1/1/2023,
      },
      follows: {
         1, {
            id: 1,
            user_id: 1,
            follows_id: 1,
         },
      },
      liked: {
         1, {
            user_id: 1,
            liked_id: 1,
            liked_type: "string",
         },
      },
      users_queued_songs: {
         1: {
            user_id: 1,
            song_id: 1,
         },
      },
   playlists: {
      1: {
         id: 1,
         userId: 1,
         song_ids: [1, 2, 3]
         title: "string",
         description: "string",
         is_private: false,
         created_at: 1/1/2023,
         updated_at: 1/1/2023,
      },
      songs: {
         1: {
            id: 1,
            album_id: 1,
            title: "string",
            duration_ms: 60,
            url: "www.url.com",
            genres: "pop",
            release_date: 1/1/2023,
            created_at: 1/1/2023,
            updated_at: 1/1/2023,
         },
   },
   albums: {
      1: {
         id: 1,
         artist_ids: 1,
         title: "string",
         cover_art: "www.url.com",
         release_date: 1/1/2023,
         genres: "pop",
         record_label: "string",
         created_at: 1/1/2023,
         updated_at: 1/1/2023,
      },
   },
      artist: {
      1: {
         id INTEGER [PK]
         user_id: 1,
         bio: "text",
         genre: "pop",
         is_band: false,
         members: [1, 2],
         created_at: 1/1/2023,
         updated_at: 1/1/2023,
      },
   },
   session: {
      user: {
         id: 1,
         username: "Demo",
         email: "demo@aa.io",
         hashedPassword: "string",
         token: "string",
         is_artist: "string",
         profile_picture: "string",
         public_name: "string",
         banner_image: "string",
      }
   },
   errors: [
         "Unauthorized",
         "Incorrect username/password combination",
         "Title cannot exceed 50 characters in length",
         "Maximum song length exceeded",
      ]
      }
   }
}
```