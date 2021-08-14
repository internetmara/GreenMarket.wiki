```javascript
{
> entities: {
> > users: {
> > > 100: {
> > > > id: 100,
						username: 'Mike Madsen',
						address: '100 Main St., San Francisco, CA 94111',
						email: 'katsRlyfe@meowmeow.hiss',
						avatar: 'kitty_mike_uwu_rawr.jpg',
						products: [200, 201],
						services: [300],
						reviews: [400],
						buyerPoints: 50,
						sellerPoints: 120
					}
			}
	}, 
	{ products: {
				200: {
					id: 200,
					category: 'food',
					subCategory: 'baking',
					rate: 'static',
					description: 'Fresh baked sourdough bread everyday! $5 a loaf!',
					address: '825 Battery St, San Francisco, CA 94111',
					avatar: '',
					pictures: [],
					reviews: []
				},
				201: {
					id: 201,
					category: 'crafts',
					subCategory: 'quilts',
					rate: 'various',
					description: 'Quilts for sale! Pre-made are $20, custom starts at $30 (depending on size)',
					address: '825 Battery St, San Francisco, CA 94111',
					avatar: '',
					pictures: [],
					reviews: []
				}
	} services: {
				300: {
					id: 300,
					category: 'technology',
					subCategory: 'software',
					rate: 'various',
					rateIncrement: 'hourly'
					description: 'I will build you a website! $25 an hour',
					address: '100 Main St., San Francisco, CA 94111',
					avatar: '',
					pictures: [],
					reviews: [401]
       }
	} reviews: {
				400: {
					id: 400,
					type: 'user',
					tableId: 100
					rating: 'good',
					description: 'Mike bought my burger and was really nice! His furry suit was offputting, tho'
				},
				401: {
					id: 401,
					type: 'service',
					tableId: 300,
					rating: 'bad',
					description: 'He gave me a computer virus!'
				}
    }
}
```