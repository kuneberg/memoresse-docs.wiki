# Persons


## Person data structure
```json
{
    "id": "PersonId",
    "ownerId": "AccountId"
    "name": ""
    "attachedAccountId": ""
    "relations": [
        {
            "relationName": ""
            "relationTo": "PersonId"
        }
    ]
}
```

## Tasks
### Backend
- [ ] Implement crud API to manage new data entity name `Person`
- [ ] add new attribute to the `Memory` structure:
```js
{
    ...
    "persons": ["PersonId"] 
}
```
### Frontend
- [ ] Implement new `Persons screen` showing user persons as a flat list
- [ ] Implement new `Edit person screen` - able to create or update a person
- [ ] On memories editict/creation add UI to choose (attach) persons to the memory

