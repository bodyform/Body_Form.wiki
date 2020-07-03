##### Description
`Add new activity`

##### Method
`POST`

##### End-point
`/activities/save/`

##### Json Input Example 1
[source,json]
----
{
   "name" : "Dança de Salão",
   "description" : "Aulas de dança de salão",
   "category" : {
      "id": "164"
   }
}
----

##### Json Output Example 1
[source,json]
----
{
   "id": 165,
   "name": "Dança de Salão",
   "description": "Aulas de dança de salão"
}
----