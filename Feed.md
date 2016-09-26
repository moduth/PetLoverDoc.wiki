# Feed System

Api documents for feed system.

## List all categories

`POST /feed/category`

### Successful sample

```json
{
  "statusCode": 0,
  "statusMessage": "",
  "data": {
    "hasMore": false,
    "list": [
      {
        "id": 1,
        "name": "All",
        "createdAt": 1474360906557,
        "lastUseAt": 1474360906557,
        "useCount": 0
      },
      {
        "id": 11,
        "name": "Cat",
        "createdAt": 1474360906557,
        "lastUseAt": 1474360906557,
        "useCount": 0
      },
      {
        "id": 12,
        "name": "Dog",
        "createdAt": 1474360906558,
        "lastUseAt": 1474360906558,
        "useCount": 0
      },
      {
        "id": 13,
        "name": "Tortoise",
        "createdAt": 1474360906558,
        "lastUseAt": 1474360906558,
        "useCount": 0
      }
    ]
  },
  "timestamp": 1474360930628
}
```

## Get feed list

`POST /feed/list`

### Request parameters

名字           | 类型     | 描述
:------------: | :----: | :---:
category    | int | default 1, which is all
page_num | int | default 1

#### Successful

```json
{
  "statusCode": 0,
  "statusMessage": "",
  "data": {
    "hasMore": false,
    "list": [
      {
        "id": 1,
        "uid": 1,
        "content": "测试Feed",
        "images": "http://album.udn.com/community/img/PSN_PHOTO/ilovenicky/f_4038323_1.jpg",
        "video": null,
        "likeCount": 3,
        "viewCount": 100,
        "createdAt": 1474870288122,
        "updatedAt": 1474870288122,
        "tags": null,
        "tag1Id": null,
        "tag2Id": null,
        "tag3Id": null,
        "categoryId": 11,
        "deleted": false
      },
      {
        "id": 2,
        "uid": 2,
        "content": "测试Feed by abner",
        "images": "http://album.udn.com/community/img/PSN_PHOTO/ilovenicky/f_4038323_1.jpg",
        "video": null,
        "likeCount": 6,
        "viewCount": 101,
        "createdAt": 1474870288123,
        "updatedAt": 1474870288123,
        "tags": null,
        "tag1Id": null,
        "tag2Id": null,
        "tag3Id": null,
        "categoryId": 11,
        "deleted": false
      },
      {
        "id": 3,
        "uid": 4,
        "content": "测试Feed by cjj",
        "images": "http://s2.buzzhand.net/uploads/75/8/198850/14142313036113.png",
        "video": null,
        "likeCount": 6,
        "viewCount": 101,
        "createdAt": 1474870288124,
        "updatedAt": 1474870288124,
        "tags": null,
        "tag1Id": null,
        "tag2Id": null,
        "tag3Id": null,
        "categoryId": 12,
        "deleted": false
      },
      {
        "id": 4,
        "uid": 3,
        "content": "测试Feed by dim",
        "images": "http://www.qv67.com/uploads/2016060809/201606080951204343.jpg",
        "video": null,
        "likeCount": 6,
        "viewCount": 101,
        "createdAt": 1474870288124,
        "updatedAt": 1474870288124,
        "tags": null,
        "tag1Id": null,
        "tag2Id": null,
        "tag3Id": null,
        "categoryId": 13,
        "deleted": false
      }
    ]
  },
  "timestamp": 1474870294079
}
```