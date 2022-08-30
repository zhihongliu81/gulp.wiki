
![diagram of gulp](https://user-images.githubusercontent.com/102339574/187500618-a3a4b9ee-60a0-48c4-ac3c-20f9b5322426.png)




```
Table users {
  id int [pk]
  first_name varchar(50) [not null]
  last_name varchar(50) [not null]
  email varchar(255) [not null, unique]
  hashed_password varchar(255) [not null]
  created_at datetime
}

Table businesses {
  id int [pk]
  user_id int
  name varchar(100) [not null]
  address vachar(255)
  city varchar(50)
  state varchar(50)
  zipcode int
  country varchar(50)
  phone_number int
  website varchar(255)
  lat decimal
  lng decimal
  min_price decimal
  max_price decimal
  created_at datetime
}

Table reviews {
  id int [pk]
  user_id int
  business_id int
  content varchar(2000)
  rating int
  created_at datetime
}

Table images {
  id int [pk]
  user_id int
  business_id int
  review_id int
  url varchar(255)
}


Ref: "users"."id" < "images"."user_id"

Ref: "businesses"."id" < "reviews"."business_id"

Ref: "users"."id" < "reviews"."user_id"

Ref: "businesses"."id" < "images"."business_id"

Ref: "reviews"."id" < "images"."review_id"

Ref: "users"."id" < "businesses"."user_id"