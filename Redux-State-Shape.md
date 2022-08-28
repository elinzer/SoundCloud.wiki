## Redux State

```js

store - {
     session: {
         user: {
           id,
           firstName,
           lastName,
           username,
           email,
           token  
         }
    },
     songs: [
         {
           id,
           userId,
           albumId,
           title,
           description,
           url,
           imageUrl
        }
    ],
     comments: {
          key: {
             user: { id, username },
             body,
             id,
             songId,
             createdAt,  
           }
    }
}


```