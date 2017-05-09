
Our API contains endpoints for getting posts. It also allows for editing the database although this requires authentication.
Our API is located at https://happynews-api.svendubbeld.nl.

# Getting Posts
All posts are returned in a paginated way. They can be received in a few ways.

## Get All Posts
#### » `https://happynews-api.svendubbeld.nl/post`
This will return all posts in a paged format. default `page` is 0 and default `size` is 20.
#### » `https://happynews-api.svendubbeld.nl/post?page={pagenumber}&size={size}`
Gets all posts but with different parameters.



#### Example JSON
```json
{
    "content": [
        {
            "uuid": "5907217ea7b11b00016e5a44",
            "source": "the-next-web",
            "sourceName": "The Next Web",
            "author": "Arno Nijhof",
            "title": "These companies are growing extremely quickly and will be the unicorns of tomorrow",
            "contentText": "For the fourth year in a row, Adyen and TNW are celebrating European startups with the Tech5. In this competition, we measure companies on growth in revenue over the last three years. ...",
            "url": "https://thenextweb.com/insider/2017/05/01/these-companies-are-growing-extremely-quickly-and-will-be-the-unicorns-of-tomorrow/",
            "imageUrls": [
                "https://cdn2.tnwcdn.com/wp-content/blogs.dir/1/files/2017/05/image3.jpg"
            ],
            "videoUrl": null,
            "publishedAt": 1493643989000,
            "indexedAt": 1493639401003,
            "positivityScore": 0.0,
            "expirationDate": null,
            "type": "article",
            "tags": [ ]
        }
    ],
    "last": false,
    "totalElements": 1,
    "totalPages": 1,
    "numberOfElements": 1,
    "sort": null,
    "first": true,
    "size": 20,
    "number": 0

}
```


## Get Post By Uuid
#### » `https://happynews-api.svendubbeld.nl/post/uuid/{uuid}`
Get a post by it's `uuid`. This will return a single post object.
#### Example JSON
```json
{
    "uuid": "5907217ea7b11b00016e5a44",
    "source": "the-next-web",
    "sourceName": null,
    "author": "Arno Nijhof",
    "title": "These companies are growing extremely quickly and will be the unicorns of tomorrow",
    "contentText": "For the fourth year in a row, Adyen and TNW are celebrating European startups with the Tech5. In this competition, we measure companies on growth in revenue over the last three years. ...",
    "url": "https://thenextweb.com/insider/2017/05/01/these-companies-are-growing-extremely-quickly-and-will-be-the-unicorns-of-tomorrow/",
    "imageUrls": [
        "https://cdn2.tnwcdn.com/wp-content/blogs.dir/1/files/2017/05/image3.jpg"
    ],
    "videoUrl": null,
    "publishedAt": 1493643989000,
    "indexedAt": 1493639401003,
    "positivityScore": 0.0,
    "expirationDate": null,
    "type": "article",
    "tags": [ ]
}
```

# Hiding Posts

# Getting Sources

