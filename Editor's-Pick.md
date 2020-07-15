# Editor's Pick (/main/editorsPick)

![Screen Shot 2020-07-06 at 2 20 16 PM](https://user-images.githubusercontent.com/41534832/86558259-dbfb5200-bf93-11ea-898e-9e1fe39fbe1c.png)

# Request

## URL
[GET] ~/main/editorsPick

## Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |

***

# Response

## Description
| 변수명 |      설명       |
|:-------|:---------------|
|editorpickIdx| 에디터's pick 인덱스 |
|illust| 컨텐츠 이미지 |
|themeIdx| 컨텐츠에 해당하는 테마 idx |



#### SUCCESS
```json
{
    "status": 200,
    "success": true,
    "message": "에디터's Pick 조회 성공",
    "data": [
        {
            "editorpickIdx": 1,
            "illust": "1st.jpg",
            "themeIdx": 2
        },
        {
            "editorpickIdx": 2,
            "illust": "2nd.jpg",
            "themeIdx": 4
        },
        {
            "editorpickIdx": 3,
            "illust": "3rd.jpg",
            "themeIdx": 1
        }
    ]
}
```


#### FAIL : 일러스트 컨텐츠가 없을 경우
```json
{
    "status": 400,
    "success": false,
    "message": "에디터's Pick 목록이 없습니다."
}
```


#### FAIL : 서버 내부 에러의 경우
```json
{
    "status": 600,
    "success": false,
    "message": "서버 내부 오류"
}
```