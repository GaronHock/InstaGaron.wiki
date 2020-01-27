```JAVASCRIPT
{
  entities: {
    	Users: {
      		1: {
        		id: 1,
        	        Username: GaronHock
			email: garonhock@yahoo.com
			photo_url:  “123453vdfvdfs”
			profile_picture: “23432424t4325q”
			biography: “I prefer staying in”
      			},
      		2: {
			id: 2,
        			Username: MichaelPowell
			email: michaelPowell@yahoo.com
      			},
      		3: {
			 id: 3,
        			Username: Alonzo Turing
			email: alonzoTuring@yahoo.com
      			},
    		},
   	Photos: {
      		1: {
        			user_id: 1,
			description: “Me holding in some bodily function”
        			photo_url: “423423456346”
     		 },
       		2: {
        			user_id: 2,
			description: “When In Vegas”
        			photo_url: “423423456346”
      		},
		3: {
        			user_id: 3,
			description: “”
        			photo_url: “423423456346”
     		 },
   	 },
	   PhotosComments: {
      		2: {	
			
			user_id: 2
        			photo_id: 1,
			comment_body: “This Photo Sucks”
     		 },
       		1: {
			user_id: 1
        			photo_id: 2,
			comment_body: “I hate Vegas”
      		},
		3: {
        			user_id: 3,
			photo_id: 1
			comment_body: “whatever”
     		 },
   	 },
	PhotoLikes: {
      		2: {	
			user_id: 2
        			photo_id: 1,
     		 },
       		1: {
			user_id: 1
        			photo_id: 2,
      		},
		3: {
        			user_id: 3,
			photo_id: 1
     		 },
   	 },

	userFollowers: {
      		2: {	
			user_id: 2
        			followed_user_id:1,
     		 },
       		1: {	
			user_id: 1
        			followed_user_id:3.
     		 },
		3: {
			user_id: 3
        			followed_user_id:1,.
     		 },
   	 },
	
	
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: [“Commont body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```
