<img width="655" alt="image" src="https://user-images.githubusercontent.com/55688122/179126762-d5d4aa4b-7a77-4708-9bda-6be3931a5cb3.png">

* MySQL2를 사용하기 위한 Entity Diagram 입니다. [제작 사이트](https://dbdiagram.io/)

```
Table board {
  id int [pk, increment]
  title varchar
  order int
}

Table card {
  id int [pk, increment]
  title varchar
  content varchar
  author varchar
  board varchar
}

Table history {
  id int [pk, increment]
  action varchar
  src varchar
  dest varchar
  target varchar
  author varchar
  created_at timestamp
}

Ref: card.board > board.id
```