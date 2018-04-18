Welcome to the open-data-api wiki!


### [공공데이터포털](https://www.data.go.kr)

국가에서 공개하는 공공데이터포털 정리 문서



## 1. API 리스트 관리
1) API 정보는 한번만 사용하면되므로 json 파일로 소유함
2) host와 service key로 그룹핑하여 관리함(API 문서단위로 그룹핑하면 문제 없을듯함)
3) json에서 그룹핑하여 사용하는 key 값은 한글로 지정하여 코드를 보고 식별하기 용이하게 함 지정
4) json을 생성하고 확인 할수 있는 페이지 개발하여 CRUD가 가능하게 만듬(처음버전에서는 추가만되게 하고 수정/삭제는 json 파일에서 직접함)
5) json에서 key값으로 service key와 path와 parameter 등의 정보를 가져옴
예제)
```json
{
  "국토부실거래가": {
    "host": "http://abcd.com/abcd",
    "service_key": "abcd1234",
    "services": {
      "아파트매매": {
        "path": "/efg",
        "format": "xml",
        "parameters": {
          "load_code": {
            "required": true,
            "type": "integer"
          }
        }
      },

      "아파트전월세": {
        "path": "/efg",
        "format": "xml",
        "parameters": {
          "load_code": {
            "required": true,
            "type": "integer"
          }
        }
      }
    }
  }
}
```










