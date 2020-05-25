# 1. API 기본정보
## 1-1. Standard 정보
| 메서드| 요청 URL | 출력 포맷 | 설명 |
|:--:   |:--    |:--:    |:--   |
|  GET  |  `/tableName/`  |  json  |  tableName의 테이블의 기준정보 전체 호출 |
|  GET  |  `/tableName/<id>`  |  json  |  tableName의 테이블의 id값에 해당하는 데이터 호출 |
|  POST  |  `/tableName/`  |  json  |  tableName의 테이블에 기준정보 추가 |
|  PUT   |  `/tableName/<id>`  |  json  |  tableName의 테이블 내 id 값 변경 |
|  DELETE  |  `/tableName/<id>`  |  json  |   tableName의 테이블 내 id 값 삭제 |
## 1-2. VIEW 정보
| 메서드 | 요청 URL | 출력 포맷 | 설명 |
|:--:   |:--    |:--:    |:--   |
|  GET  |  `/tableName/`  |  json  |  tableName의  테이블의 뷰정보 전체 호출  |
|  GET  |  `/tableName/<id>`  |  json  |  tableName의 테이블에 id값에 해당하는 데이터 호출  |

# 2. 요청변수
## 2-1. Standard ID 정보 추가, 수정
| 요청 변수명 | 타입 | 필수 여부	 | 기본값 | 설명|
|:--:   |:--:    |:--:    |:--   |:-- |
|  cst_id  |  String |  Y  |    |  고객 아이디, Demand Plan의 부모 데이터  |
|  prod_id |  String |  Y  |    |  제품 아이디, Demand Plan의 부모 데이터  |
|  lot_id |  String |  Y  |    |  재공품 아이디, EQP Plan의 부모 데이터  |
|  eqp_id |  String |  Y  |    |  설비 아이디,  EQP Plan의 부모 데이터 |
|  create_t |  Datetime|  N  |    |  데이터 입력 시간  |
|  update_t |  Datetime|  N  |  datetime.now  |  데이터 수정 시간  |

###추가방식
```
{
	"id": "DM0003"
}
```

## 2-2. Plan Demand 정보 수정하기
| 요청 변수명 | 타입 | 필수 여부	 | 기본값 | 설명|
|:--:   |:--:    |:--:    |:--   |:-- |
|  id  |  String |  Y  |    |  요청정보 아이디  |
|  prod_id |  String |  Y  |    |  제품 아이디, std_prod 참조 |
|  cst_id |  String |  Y  |    |  고객 아이디, std_cst 참조  |
|  due_d |  Datetime |  Y  |  'Not Determined'  |  마감 기한  |
|  qty |  Integer |  Y  |  'Not Determined'  |  요청 갯수  |


```python
class LotSize(db.Model): # tb_ist_lot_size
    __tablename__ = 'tb_ist_lot_size'
    id = db.Column(db.Integer, primary_key = True)
```