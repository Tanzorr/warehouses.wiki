# structure DB

## Reservation
* id: int,
* status: enum [Active, Canseled, Expared, Cominted],
* comment: optional string,
* expared_at DateTime,
* created_at DateTime,
* updated_at DAteTime


## Reservation Item
* id: int,
* product_id: int,
* reservation:int,
* amount: int

Actions
crud,
cancel,
commit,


