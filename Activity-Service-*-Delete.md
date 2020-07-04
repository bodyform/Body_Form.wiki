##### Description
`Remove an existing activity`

##### Method
`DELETE`

##### End-point
`/activities/delete/{id}`

##### Json Input Example 1
[source,json]
----
{
   "name" : "Judô",
   "description" : "Aulas de judô",
   "category" : {
      "id": "76"
   }
}
----

##### Json Output Example 1
[source,json]
----
{
    "id": 165,
    "name": "Judô",
    "description": "Aulas de judô"
}
----