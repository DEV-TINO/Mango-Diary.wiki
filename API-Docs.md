# API Documentation

- Host
`http://18.117.80.209:3333/`

## Endpoints

### 1. Get All Emoji

- **Endpoint:** `/emoji/all`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `data`: Array of objects containing:
    - `emoji_id`: Integer (unique)
    - `emoji_type`: String (e.g. 'MJ', 'JY')
    - `emoji_color_type`: String (e.g., 'gray')
    - `emoji_name`: String
    - `emoji_subtitle`: String
    - `emoji_image`: URL string
- **Response Example:**
```json
{
  "data": [
    {
      "emoji_id": 0,
      "emoji_type": "MJ",
      "emoji_color_type": "gray",
      "emoji_name": "happy",
      "emoji_subtitle": "한줄정보...",
      "emoji_image": "https://cdn.pixabay.com/photo/2016/03/31/19/58/avatar-1295429_960_720.png"
    },
    {
      "emoji_id": 1,
      "emoji_type": "MJ",
      "emoji_color_type": "color",
      "emoji_name": "happy",
      "emoji_subtitle": "한줄정보...",
      "emoji_image": "https://cdn.pixabay.com/photo/2016/03/31/19/58/avatar-1295429_960_720.png"
    }
  ]
}
```


### 2. Get Emoji

- **Endpoint:** `/emoji/:emoji_id`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `data`: Object containing:
    - `emoji_id`: Integer (unique)
    - `emoji_type`: String
    - `emoji_color_type`: String
    - `emoji_name`: String
    - `emoji_subtitle`: String
    - `emoji_image`: URL string
- **Response Examples:
```json
{
  "data": {
    "emoji_id": 0,
    "emoji_type": "MJ",
    "emoji_color_type": "gray",
    "emoji_name": "happy",
    "emoji_subtitle": "한줄정보...",
    "emoji_image": "https://cdn.pixabay.com/photo/2016/03/31/19/58/avatar-1295429_960_720.png"
  }
}
```

### 3. Get All Posts

- **Endpoint:** `/post/all`
- **Method:** `POST`
- **Request:**
  - `post_month`: String (format: '01' ~ '12')
  - `post_year`: String (e.g., '2019')
  - `post_type`: String (e.g. 'MJ', 'JY')
- **Request Example:**
```json
{
  "post_month": "01",
  "post_year": "2019",
  "post_type": "MJ"
}
```
- **Response:**
  - `data`: Array of objects containing:
    - `post_id`: Integer (unique)
    - `post_date`: String (format: '01' ~ '31')
    - `post_emoji_id`: Integer (unique)
- **Response Examples:**
```json
{
  "data": [
    {
      "post_id": 0,
      "post_date": "03",
      "post_emoji_id": 0
    }
  ]
}
```

### 4. Get Post

- **Endpoint:** `/post/:post_id`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `data`: Object containing:
    - `post_id`: Integer (unique)
    - `post_type`: String (e.g. 'MJ' or 'JY')
    - `post_year`: String
    - `post_month`: String (format: '01' ~ '12')
    - `post_date`: String (format: '01' ~ '31')
    - `post_emoji_id`: Integer (unique)
    - `post_content`: String
    - `post_upload_image`: URL string
- **Response Examples:**
```json
{
  "data": {
    "post_id": 0,
    "post_type": "MJ",
    "post_year": "2019",
    "post_month": "01",
    "post_date": "03",
    "post_emoji_id": 0,
    "post_content": "내용",
    "post_upload_image": "https://cdn.pixabay.com/photo/2016/03/31/19/58/avatar-1295429_960_720.png"
  }
}
```

### 5. Create Post

- **Endpoint:** `/post/create`
- **Method:** `POST`
- **Request:**
  - `post_type`: String (e.g. 'MJ' or 'JY')
  - `post_year`: String
  - `post_month`: String (format: '01' ~ '12')
  - `post_date`: String (format: '01' ~ '31')
  - `post_emoji_id`: Integer (unique)
  - `post_content`: String
  - `post_upload_image`: URL string
- **Request Example:**
```json
{
  "post_year": "2019",
  "post_month": "01",
  "post_date": "03",
  "post_emoji_id": 0,
  "post_content": "내용",
  "post_upload_image": "https://cdn.pixabay.com/photo/2016/03/31/19/58/avatar-1295429_960_720.png"
}
```
- **Response:**
  - `success`: Boolean
  - `post_id`: Integer (unique)
- **Response Examples:**
```json
{
  "success": true,
  "post_id": 0
}
```