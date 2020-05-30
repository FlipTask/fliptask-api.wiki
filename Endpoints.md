## Success response format
```json
{
    "error": false,
    "data": null
}
```

## Error response format
```json
{
    "error": true,
    "data": null,
    "messages": {
        "firstName": "First Name is required.",
        "lastName": "Last Name is required.",
        "email": "Valid email is required"
    }
```



### `GET /model/` [ List ]
<details>

#### Query params
* `query` firstName="Anshul"
* `limit` integer value, defaults to page size
* `page` pagination page
* `sort_by` "-createdAt name" will sort by createdAt DESC, name ASC
* `include` populated related models, e.g. **createdOrganisations** in /user/ , **members** in /organisation/ This can be checked via model and association definitions

#### Response
```json
{
    "error": false,
    "data": {
        "rows": [
            {
                "id": 2,
                "firstName": "1",
                "lastName": "one",
                "email": "one@gmail.com",
                "phone": null,
                "password": null,
                "isEmailVerified": null,
                "isPhoneVerified": null,
                "createdAt": "2020-05-30T18:35:10.000Z",
                "updatedAt": "2020-05-30T18:35:10.000Z",
                "deletedAt": null
            },
            {
                "id": 3,
                "firstName": "2",
                "lastName": "two",
                "email": "two@gmail.com",
                "phone": null,
                "password": null,
                "isEmailVerified": null,
                "isPhoneVerified": null,
                "createdAt": "2020-05-30T18:35:18.000Z",
                "updatedAt": "2020-05-30T18:35:18.000Z",
                "deletedAt": null
            }
        ],
        "count": 8,
        "page": 1,
        "page_size": 2,
        "limit": 2
    }
}
```

</details> 


### `POST /model/` [ Create ]


### `GET /model/:id` [ Retrieve ] 
Supports `include` as described in [ List ] above.

### `PATCH /model/:id` [ Update ] 

### `DELETE /model/:id` [ Delete ]
Soft deletes entry with id specified.


