## Feed

### GET /feeds/following/:userid
> 팔로우한 사용자들의 게시물 목록 조회

- **Required**

| Key      | Container | DataType | Detail  |
| -------- | --------- | -------- | ------- |
| `userid` | PARAM     | Integer  | User ID |

- **Response**

```json=
[
    {
    	_ID: "507f1f77bcf86cd799439011",
    	author: {
    	    _ID: "507f1f77bcf86cd799439011",
    	    username: "JuHyeon-Lee",
    	    profile_img: "https://......"
    	},
    	created_at: "2020-11-23T09:00:00.000Z",
    	updated_at: "2020-11-23T09:00:00.000Z",
        like: ["507f...", "507f...", ...],
    	content: "TIL",
    	location: "Seoul, Korea",
    	imgUrl: [url1, url2, ...],
    	comments:[
        	{
    		    commentId: "507f1f77bcf86cd799439011", // 추후 논의
    		    author: {
    		        _ID: "507f1f77bcf86cd799439011",
    		        username: "HyoJoon Cha", 
    		        profile_img: "https://......"
    		    },
    		    like: ["507f...", "507f...", ...],
                content: "Wow!",
    		    created_at: "2020-11-23T09:00:00.000Z",
    		    updated_at: "2020-11-23T09:00:00.000Z",
    		    comments: [comment1, comment2, ...]
    		}, 
            { 
                ...
            } 
        ]
    },
    { 
        ...
    },
    ...
]
```

### GET /feeds/explore
> 탐색창 피드 조회 (모든 피드 조회)

- **Required** : NONE
- **Response**

```json=
[
    {
    	_ID: "507f1f77bcf86cd799439011",
    	author: {
    	    _ID: "507f1f77bcf86cd799439011",
    	    username: "JuHyeon-Lee",
    	    profile_img: "https://......"
    	},
    	created_at: "2020-11-23T09:00:00.000Z",
    	updated_at: "2020-11-23T09:00:00.000Z",
        like: ["507f...", "507f...", ...],
    	content: "TIL",
    	location: "Seoul, Korea",
    	imgUrl: [url1, url2, ...],
    	comments:[
        	{
    		    commentId: "507f1f77bcf86cd799439011", // 추후 논의
    		    author: {
    		        _ID: "507f1f77bcf86cd799439011",
    		        username: "HyoJoon Cha", 
    		        profile_img: "https://......"
    		    },
    		    like: ["507f...", "507f...", ...],
                content: "Wow!",
    		    created_at: "2020-11-23T09:00:00.000Z",
    		    updated_at: "2020-11-23T09:00:00.000Z",
    		    comments: [comment1, comment2, ...]
    		}, 
            { 
                ...
            } 
        ]
    },
    { 
        ...
    },
    ...
]
```

### GET /feeds/user/:id
> 해당 유저 게시물 조회

- **Required**

| Key      | Container | DataType | Detail  |
| -------- | --------- | -------- | ------- |
| `userid` | PARAM     | Integer  | User ID |

- **Response**

```json=
[
    {
    	_ID: "507f1f77bcf86cd799439011",
    	author: {
    	    _ID: "507f1f77bcf86cd799439011",
    	    username: "JuHyeon-Lee",
    	    profile_img: "https://......"
    	},
    	created_at: "2020-11-23T09:00:00.000Z",
    	updated_at: "2020-11-23T09:00:00.000Z",
        like: ["507f...", "507f...", ...],
    	content: "TIL",
    	location: "Seoul, Korea",
    	imgUrl: [url1, url2, ...],
    	comments:[
        	{
    		    commentId: "507f1f77bcf86cd799439011", // 추후 논의
    		    author: {
    		        _ID: "507f1f77bcf86cd799439011",
    		        username: "HyoJoon Cha", 
    		        profile_img: "https://......"
    		    },
    		    like: ["507f...", "507f...", ...],
                content: "Wow!",
    		    created_at: "2020-11-23T09:00:00.000Z",
    		    updated_at: "2020-11-23T09:00:00.000Z",
    		    comments: [comment1, comment2, ...]
    		}, 
            { 
                ...
            } 
        ]
    },
    { 
        ...
    },
    ...
]
```

### POST /feed
> 게시글 작성

- **Required**

| Key         | Container | DataType | Detail    |
| ----------- | --------- | -------- | --------- |
| `img_url`   | BODY      | String   | url       |
| `content`   | BODY      | String   | text      |
| `location`  | BODY      | String   | location  |
| `tag`       | BODY      | Integer  | user tag  |
| `author_id` | BODY      | String   | author id |

- **Response**

```json=
{
    message: "success"
}
```

### POST /feed/like
> 게시물 좋아요 상태 변경

- **Required**

| Key         | Container | DataType | Detail             |
| ----------- | --------- | -------- | ------------------ |
| `feed_id`   | BODY      | String   | feed id            |
| `user_id`   | BODY      | String   | user id            |
| `status`    | BODY      | int      | like(1), unlike(0) |

- **Response**

```json=
{
    message: "success"
}
```

<br>

## Comment

### POST /comment
> 댓글 작성

- **Required**

| Key         | Container | DataType | Detail     |
| ----------- | --------- | -------- | ---------- |
| `author_id` | BODY      | String   | author id  |
| `feed_id`   | BODY      | String   | feed id    |
| `parent`    | BODY      | String   | comment id |

- **Response**

```json=
{
    message: "success"
}
```

### POST /comment/like
> 댓글 좋아요 상태 변경

- **Required**

| Key          | Container | DataType | Detail            |
| ------------ | --------- | -------- | ----------------- |
| `feed_id`    | BODY      | String   | feed id           |
| `parent_id`  | BODY      | String   | parent comment id |
| `comment_id` | BODY      | String   | comment id        |
| `status`     | BODY      | int      | like(1),unlike(0) |

- **Response**

```json=
{
    message: "success"
}
```

## User

### GET /user/profile/:id
> 유저 프로필 정보 조회 (email, name, username ...)

### POST /user/profile
> 유저 프로필 정보 수정

### GET /user/alarm/:id
> 유저 알림 설정 정보 조회

### POST /user/alarm
> 유저 알림 수정

### GET /user/history
> 유저 알림 내역 조회

## Search

### GET /search/tag
> 태그 검색 조회

### GET /search/suggest
> 추천 검색 조회

## Message

### POST /message
