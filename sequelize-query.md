# Sequelize를 이용한 ORM 정리

## SELECT

Query

```SQL
SELECT * FROM table_name where id=${id} LIMIT 1;
```

ORM

```javascript
await table_name.findOne({
  where: {
    id: id,
  },
});
```

Return

```json
{
  "id": 1,
  "column1": "column1 TEST",
  "column2": "column2 TEST",
  "createdAt": "2020-05-28T04:08:54.000Z",
  "updatedAt": "2020-05-28T04:37:18.000Z",
  "deletedAt": null
},
```

Query

```SQL
SELECT column1, column2 FROM table_name where id=${id};
```

ORM

```javascript
await table_name.findAll({
  where: {
    id: id,
  },
  attributes: ["column1", "column2"],
});
```

Return

```json
{
  [
    "column1": "column1 TEST",
    "column2": "column2 TEST",
  ],
},
```

## INSERT

Query

```SQL
INSERT INTO table_name ('column1', 'column2') VALUES ('column1 TEST', 'column2 TEST');
```

ORM

```javascript
await table_name.create({
  column1: "column1 TEST",
  column2: "column2 TEST",
});
```

변수명이 column명과 같다면 다음과 같은 코드가 가능하다.

```javscript
await table_name.create({
  column1,
  column2
});
```

Return

```javascript
if (suceess) return 1;
else return 0;
```

## UPDATE

Query

```SQL
UPDATE table_name SET column1='update co1', column2='update co2' WHERE id=1;
```

ORM

```javascript
await table_name.update(
  {
    column1: "update co1",
    column2: "update co2",
  },
  {
    where: {
      id: 1,
    },
  }
);
```

변수명이 column명과 같다면 다음과 같은 코드가 가능하다.

```javascript
await FAQ.update(
  {
    column1,
    column2,
  },
  {
    where: {
      id: 1,
    },
  }
);
```

Return

```javascript
if (suceess) return 1;
else return 0;
```

## DELETE

Query

```SQL
DELETE FROM table_name WHERE id=1;
```

ORM

```javascript
await table_name.destroy({
  where: {
    id: 1,
  },
});
```

Return

```javscript
if(suceess) return 1;
else return 0;
```

## JOIN

Query

```SQL
SELECT b.column1, b.coulmn2, v.column3, v.coulmn4 FROM table1 as b
  JOIN  table2 as v
  ON b.id = v.id;
```

ORM

```javascript
await table1.findAll({
  include: [
    model: table2
      where: {
        id: id
      }
  ]
})
```

Return

조인된 테이블 결과
