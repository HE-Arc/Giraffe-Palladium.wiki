# Schéma d'interaction

![schema-interaction_revue-2022-12-04](https://user-images.githubusercontent.com/80265286/205507072-ecf964d3-1916-4023-a9a2-93c86df91386.png)

<details> 
  <summary>Ancienne version (prévu initialement)</summary>

![schema-interaction](https://user-images.githubusercontent.com/80265286/198898714-3e94dcb3-2bda-416a-aa58-87d2f97d1468.png)
</details>


# Diagramme de la base de donnée


![dbdiagram-io - Shema_revue-2022-12-10](https://user-images.githubusercontent.com/80265286/206851536-fea9f21e-31d0-4b3e-9ae3-e17d6a585338.png)

<details> 
  <summary>Code pour le générer sous dbdiagram.io</summary>
  
```
// Creating tables
Table Users {
  id int [pk]
  email varchar [not null, unique]
  password varchar [not null]
  name varchar [not null] // will be displayed to others users
  description varchar [null, default: null] // user is free to add some information about him
}

Table Items {
  id int [pk]
  owner_id int [not null] // not the owner of the item, but the owner who created the item
  title varchar [not null]
  description varchar [null, default: null]
  listed bool [default: true]
}


Table Shares {
    id int [pk]
    item_id int [not null]
    lender_id int [null, default: null]
    borrower_id int [null, default: null]
    nonuser_lender varchar [null, default: null] // If we lender an item to a user not registered in the DB
    nonuser_borrower varchar [null, default: null] // If we borrow an item to a user not registered in the DB
    since datetime [null, default: null]
    deadline datetime [null, default: null]
    terminated bool [default: false] // the object was returned
}

Table Asks {
  id int [pk]

  item_id int [not null]
  borrower_id int [not null]
}


// Creating references
// > many-to-one; < one-to-many; - one-to-one; <> many-to-many
Ref: Users.id < Items.owner_id
Ref: Users.id < Shares.lender_id // 0 to 1 to allow non registered user
Ref: Users.id < Shares.borrower_id // 0 to 1 to allow non registered user
Ref: Items.id < Shares.item_id
Ref: Asks.item_id > Items.id
Ref: Asks.borrower_id > Users.id
```
</details>

<details> 
  <summary>Ancienne version (prévu initialement)</summary>

![dbdiagram-io - Shema](https://user-images.githubusercontent.com/80265286/199251118-9b5851fa-a632-4ee8-b473-f406d7f9c118.png)
</details>
