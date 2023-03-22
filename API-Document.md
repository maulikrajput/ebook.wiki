Endpoint : /sanctum/csrf-cookie
-----------------------------------------------------------------
Endpoint : /api/login
Method : POST
params : {
    'email' : 'admin@gmail.com',
    'password' : 'admin@123'
}

Response :

status code : 422
{
    "success": false,
    "message": "Unautorised"
}

status code : 200
{
    "success": true,
    "data": [],
    "message": "Admin login successfully"
}
-----------------------------------------------------------------
Endpoint : /api/logout
Method : POST
Response :
status code : 200
{
    "success": true,
    "data": [],
    "message": "Logout successfully"
}

Endpoint : /api/books
method : GET
Query param : {
    page : 1
}
Response :
{
    "current_page": 1,
    "data": [
        {
            "id": 1,
            "title": "Alice, 'and those.",
            "author": "Donnell McCullough",
            "genre": "Et",
            "description": "Alice was too slippery; and when Alice had no very clear notion how long ago anything had happened.) So she called softly after it, 'Mouse dear! Do come back with the dream of Wonderland of long.",
            "isbn": "9791218903573",
            "image": "03212023042525641931b5a50cb.png",
            "published": "2021-02-01",
            "publisher": "Ut Libero",
            "created_at": "2023-03-21T04:25:25.000000Z",
            "updated_at": "2023-03-21T04:25:25.000000Z"
        }
        .
        .
        .
    ],
    "first_page_url": "http://localhost:8000/api/books?page=1",
    "from": 1,
    "last_page": 10,
    "last_page_url": "http://localhost:8000/api/books?page=10",
    "links": [
        {
            "url": null,
            "label": "&laquo; Previous",
            "active": false
        },
        {
            "url": "http://localhost:8000/api/books?page=1",
            "label": "1",
            "active": true
        }
        .
        .
        .
        {
            "url": "http://localhost:8000/api/books?page=2",
            "label": "Next &raquo;",
            "active": false
        }
    ],
    "next_page_url": "http://localhost:8000/api/books?page=2",
    "path": "http://localhost:8000/api/books",
    "per_page": 10,
    "prev_page_url": null,
    "to": 10,
    "total": 100
}
-----------------------------------------------------------------
Endpoint : api/books/add | api/books/update
Method : POST
{
    id : "XXX",
    "title" : "XXX",
    "author" : "XXX"
    "genre" : "XXX"
    "description" : "XXX"
    "isbn" : "XXX"
    "file" : FileObject
    "published" : "XXX"    
    "publisher" : "XXX"    
}
Response :
status code : 422
{
    "message": "The title field is required. (and 7 more errors)",
    "errors": {
        "title": [
            "The title field is required."
        ],
        "author": [
            "The author field is required."
        ],
        "genre": [
            "The genre field is required."
        ],
        "description": [
            "The description field is required."
        ],
        "isbn": [
            "The isbn field is required."
        ],
        "file": [
            "The file field is required."
        ],
        "published": [
            "The published field is required."
        ],
        "publisher": [
            "The publisher field is required."
        ]
    }
}
status code : 200
{
    "success": true,
    "data": [],
    "message": "Book added/update successfully"
}
-----------------------------------------------------------------
Endpoint : api/books/edit/{id}
Method: GET
Response :
{
    "id": 102,
    "title": "AAAAA",
    "author": "aasda",
    "genre": "sdfs",
    "description": "sdfsd",
    "isbn": "4545444543",
    "image": "20230321182217.png",
    "published": "2023-03-30",
    "publisher": "sfsdfsdf",
    "created_at": "2023-03-21T18:22:18.000000Z",
    "updated_at": "2023-03-21T18:30:53.000000Z"
}
-----------------------------------------------------------------
Endpoint : /api/books/delete/{id}
METHOD : DELETE
status code : 200
{
    "success": true,
    "data": [],
    "message": "Book deleted successfully"
}
-------------------------------------------------------------
Endpoint : api/search?page={x}
Method : POST
{
    "query": "xx",
    "orderBy": "recently_published",
    "selectedGenres": [],
    "publishedFrom": "",
    "publishedTo": ""
}
Response: 
{
    "current_page": 1,
    "data": [
        {
            "id": 34,
            "title": "Time!' 'Perhaps.",
            "author": "Hiram Howell",
            "genre": "Tempore",
            "description": "Alice got up this morning, but I THINK I can listen all day about it!' and he called the Queen, and in another minute the whole pack of cards, after all. I needn't be afraid of interrupting him,).",
            "isbn": "9781296480493",
            "image": "032120230427056419321974041.png",
            "published": "2023-02-22",
            "publisher": "Ullam Maxime",
            "created_at": "2023-03-21T04:27:05.000000Z",
            "updated_at": "2023-03-21T04:27:05.000000Z"
        },
        .
        .
        .
    ],
    "first_page_url": "http://localhost:8000/api/search?page=1",
    "from": 1,
    "last_page": 10,
    "last_page_url": "http://localhost:8000/api/search?page=10",
    "links": [
        {
            "url": null,
            "label": "&laquo; Previous",
            "active": false
        },
        {
            "url": "http://localhost:8000/api/search?page=1",
            "label": "1",
            "active": true
        },
        .
        .
        .
        {
            "url": "http://localhost:8000/api/search?page=2",
            "label": "Next &raquo;",
            "active": false
        }
    ],
    "next_page_url": "http://localhost:8000/api/search?page=2",
    "path": "http://localhost:8000/api/search",
    "per_page": 10,
    "prev_page_url": null,
    "to": 10,
    "total": 96
}
-----------------------------------------------------------------
Endpoint : api/genres
Method : GET
Response : 
[
    {
        "genre": "Accusantium"
    },
    {
        "genre": "Aliquam"
    },
    .
    .
    .
]
-----------------------------------------------------------------
Endpoint : api/product/{id}
Method: GET
Response :
{
    "id": 102,
    "title": "AAAAA",
    "author": "aasda",
    "genre": "sdfs",
    "description": "sdfsd",
    "isbn": "4545444543",
    "image": "20230321182217.png",
    "published": "2023-03-30",
    "publisher": "sfsdfsdf",
    "created_at": "2023-03-21T18:22:18.000000Z",
    "updated_at": "2023-03-21T18:30:53.000000Z"
}
-----------------------------------------------------------------