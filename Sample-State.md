```js
{
	entities: {
		users: {
			4: {
				id: 4,
				username: "Trey",
				is_artist?: true,
				artist_name: "Phish",
				language: "English",
				location: "New York City, USA",
				genre: "Rock",
				email: "bigred@phish.com",
				profile_pic: "bigred.jpg",
				band_pic: 'theboys.jpg',
				banner: "bakersdozen.jpg",
				personal_website: "www.phish.com",
				about: "The phab phour from Vermont, founded in 1983...",
				collections: 115
			},
			5: { // (Note to PM: this is a barebones user who has entered ONLY required info (not null))
				id: 5,
				username: "dad",
				is_artist?: false,
				language: "English",
				email: "bigred@phish.com",
			}
		},
		albums: {
			15: {
				id: 15,
				title: "Sigma Oasis",
				genre: "Rock",
				release_date: "2020-04-02",
				price: 9.99,
				artist_id: 4,
				track_ids: [4,5,6],
				credits: "Produced by Vance Powell...",
				description: "Phish is back baby...",
				is_live?: false,
				album_art: "fuego.jpg"
			},
			16: {
				id: 16,
				title: "Live at MPP: 08.15.2015",
				genre: "Rock",
				release_date: "2015-08-15",
				price: 0, // (Note to PM: price of 0 displays as a "FREE" download
				artist_id: 4,
				track_ids: [7],
				credits: null,
				description: "First of two nights at Merriweather Post Pavillion...",
				is_live?: true,
				album_art: null
			}
		},
		tracks: {
			4: {
				id: 4,
				track_name: "Mercury",
				track_num: "4",
				album_id: 15
			},
			5: {
				id: 5,
				track_name: "Steam",
				track_num: 5,
				album_id: 15
			},
			6: {
				id: 6,
				track_name: "Thread",
				track_num: 6,
				album_id: 15
			},
			42: {
				id: 42,
				track_name: "Tweezer",
				track_num: 11,
				album_Id
			}
		},
		collections: {
			115: {
				id: 115,
				track_ids: [4,5,6,42],
				user_id: 4
			}
		},
		session: { currentUserId: 4 },
		ui: {
			modal: true/false,
			currentSong: 3,
			currentTime: 421,
		},
		errors: {
			login: ["Invalid username or password"],
			albumUpload: [".flac file exceeds maximum size of 291MB"],
			paymentInfo: ["Please enter your zipcode"],
			linkArtist: ["No artist matches that name"]
		}
	}
}
```