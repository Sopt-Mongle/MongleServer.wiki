# Editor's Pick (/main/editorsPick)

<img width="272" alt="main" src="https://user-images.githubusercontent.com/58289478/87680658-a8e96780-c7b8-11ea-894f-4c5a15c65ea5.png">

# Request

## URL
[GET] ~/main/editorsPick

## Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |

_토큰 필요 없음_

***

# Response

## Description
| 변수명 |      설명       |
|:-------|:---------------|
|editorpickIdx| 에디터's pick 인덱스 |
|illust| 컨텐츠 이미지 |
|themeIdx| 컨텐츠에 해당하는 테마 idx |
|sentenceNum| 테마 안에 속해있는 문장 개수 |



#### SUCCESS
```json
{
    "status": 200,
    "success": true,
    "message": "에디터's Pick 조회 성공",
    "data": [
        {
            "editorpickIdx": 7,
            "illust": "IMG_0365.JPG",
            "themeIdx": 28,
            "sentenceNum": 3
        },
        {
            "editorpickIdx": 8,
            "illust": "IMG_0370.JPG",
            "themeIdx": 41,
            "sentenceNum": 0
        },
        {
            "editorpickIdx": 9,
            "illust": "IMG_0374.JPG",
            "themeIdx": 42,
            "sentenceNum": 1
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