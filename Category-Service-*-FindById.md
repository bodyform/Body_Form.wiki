##### Description
`Returns specific category if exist`

##### Method
`GET`

##### End-point
`/categories/findById/{id}`

##### Json Output Example 1
[source,json]
----
{
    "id": 164,
    "name": "Dança",
    "description": "Aulas de dança",
    "activities": [
        {
            "id": 166,
            "name": "Street Dance",
            "description": "Aulas de street dance"
        }
    ]
}
----