# Cloud Computing — FastAPI 학습 저장소

FastAPI 프레임워크와 Uvicorn 서버를 중심으로, **기초 Web API → Pydantic 데이터 검증 → SQLAlchemy ORM → 요청/응답 모델 → 의존성 주입 → 종합 예제(FastAPI + ORM)** 순서로 학습한 내용을 정리한 저장소입니다.

| 단계 | 파일 | 내용 |
|---|---|---|
| 1. FastAPI 기초 | `main1.py` ~ `main4.py`, `Part1.http` | 라우팅, HTTP 메서드, 경로/쿼리 파라미터 |
| 2. Pydantic | `pydantic.ipynb` | 타입 힌트, `BaseModel`, `Field()`, 중첩 모델, Validator |
| 3. ORM (SQLAlchemy) | `ORM1.ipynb`, `ORM2.ipynb` | Engine, 트랜잭션, Session, `sessionmaker`, 객체 상태 관리 |
| 4. 요청 body / 응답 모델 | `10주차~/main5.py`, `10주차~/main6.py` | BaseModel로 body 받기, `response_model`, 상태 코드, `HTTPException` |
| 5. 의존성 주입 (DI) | `10주차~/main9.py`, `main11.py`, `main14.py`, `yield13.ipynb` | `Depends()`, sub-dependency, 캐싱, yield 의존성, 제너레이터 |
| 6. 종합 예제 | `main15.py`, `Part2.http` | FastAPI + SQLAlchemy + Pydantic으로 만든 DB 기반 Todo CRUD API |
| 7. AWS 기초 (12주차) | `12주차/` | AWS 기초 강의 자료, MFA 설정 안내 링크 |

---

## ⚙️ 설치

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows (macOS/Linux: source .venv/bin/activate)
pip install fastapi uvicorn pydantic sqlalchemy
```

노트북(`.ipynb`)은 VS Code의 Jupyter 확장이나 Jupyter Notebook으로 실행합니다.

---

# Part 1. FastAPI 기초

`main1.py` → `main4.py` 순서로 기능이 하나씩 추가되는 구조로 되어 있습니다.

## 📌 실행 방법

```bash
uvicorn main1:app --reload
```

- 파일명에 따라 `main1`, `main2`, `main3`, `main4`로 바꿔서 실행하면 됩니다.
- `10주차~` 폴더의 파일은 해당 폴더로 이동한 뒤 실행합니다: `cd 10주차~` → `uvicorn main6:app --reload`
- `--reload`: 코드 저장 시 서버 자동 재시작 (개발용 옵션)
- 요청 테스트는 `.http` 파일(Part1.http) 또는 `http://127.0.0.1:8000/docs`(Swagger UI)로 가능합니다.

---

## 📁 main1.py — 기본 라우팅

FastAPI의 가장 기본 단위인 **path operation**(데코레이터 + 함수)을 다룹니다.

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def root():
    return {"message": "hello"}
```

- `app = FastAPI()`: ASGI 애플리케이션 객체 생성
- `@app.get("/")`: GET + `/` 요청이 들어오면 아래 함수를 호출하라는 의미의 데코레이터
- 요청은 **메서드 + 데이터(경로/쿼리/body/header) + URL**로 구성됨

---

## 📁 main2.py — HTTP 메서드별 라우팅 (CRUD)

같은 경로라도 메서드가 다르면 다른 함수로 라우팅되는 것을 보여줍니다.

```python
@app.get("/todos")
def get_todos():
    return {"method": "GET", "message": "할 일 목록을 조회합니다"}

@app.post("/todos")
def create_todo():
    return {"method": "POST", "message": "할 일을 생성합니다"}

@app.put("/todos")
def update_todo():
    return {"method": "PUT", "message": "할 일을 수정합니다"}

@app.delete("/todos")
def delete_todo():
    return {"method": "DELETE", "message": "할 일을 삭제합니다"}
```

| 메서드 | 의미 |
|---|---|
| GET | 조회 (READ) |
| POST | 생성 (CREATE) |
| PUT | 수정 (UPDATE) |
| DELETE | 삭제 (DELETE) |

---

## 📁 main3.py — 실제 데이터 + 경로 파라미터

메모리 리스트(`todos`)를 두고, 실제로 데이터를 조회/수정하는 로직을 추가합니다.

```python
todos = [
    {"id": 1, "title": "우유 사기", "completed": False},
    {"id": 2, "title": "책 반납하기", "completed": True},
    {"id": 3, "title": "빨래하기", "completed": False},
]

@app.get("/todos/{id}")
def get_todo(id: int):
    for todo in todos:
        if todo["id"] == id:
            return todo
    return {"error": "찾을 수 없습니다"}
```

- **경로 파라미터**: `{id}` 형태로 URL에 값을 직접 실어 전달
- 타입을 `int`로 명시하면 FastAPI가 자동으로 타입 검증 + 에러 응답(422) 생성

---

## 📁 main4.py — 쿼리 파라미터, 검색, 페이지네이션

가장 확장된 버전으로, 다양한 **쿼리 파라미터** 처리 패턴을 다룹니다.

```python
from typing import Optional, List
from fastapi import Query

@app.get("/todos")
def get_todos(completed: Optional[bool] = None):
    if completed is None:
        return todos
    return [todo for todo in todos if todo["completed"] == completed]

@app.get("/todos/search")
def search_todos(completed: Optional[bool] = None, title: Optional[str] = None):
    ...

@app.get("/todos/page")
def get_todos_page(page: int = 1, size: int = 10):
    ...

@app.get("/todos/keyword")
def get_todos_by_keyword(keyword: str):
    ...

@app.get("/todos/tags")
def get_todos_by_tags(tags: List[str] = Query(default=[])):
    ...
```

| 기능 | 설명 |
|---|---|
| 선택적 필터링 | `?completed=true` 같은 옵션 쿼리 파라미터 |
| 복합 검색 | `completed` + `title` 동시 조건 검색 |
| 페이지네이션 | `page`, `size` 파라미터로 데이터 나눠서 응답 |
| 필수 쿼리 파라미터 | 값이 없으면 422 에러 (예: `keyword`) |
| 리스트형 쿼리 파라미터 | `tags=긴급&tags=집안일`처럼 반복 전달 → 리스트로 처리 |

---

# Part 2. Pydantic — 데이터 검증/변환 (`pydantic.ipynb`)

파이썬의 타입 힌트는 강제성이 없지만, FastAPI는 **Pydantic(`BaseModel`)** 을 이용해 서버 측에서 타입 체킹을 엄격하게 수행합니다.

### 타입 힌트
| 분류 | 예시 |
|---|---|
| 단순 타입 | `str`, `int`, `float`, `bool`, `bytes`, `date`, `datetime`, `UUID`, `Decimal`, `Path` |
| 제네릭(컨테이너) 타입 | `list[X]`, `dict[K, V]` |
| BaseModel(중첩 모델) 타입 | `User`, `list[Todo]` |
| Union 타입 | `X \| Y`, `Optional[X]` |
| 정해진 값만 허용 | `Enum`, `Literal` |

### BaseModel
```python
from pydantic import BaseModel, Field

class TodoCreate(BaseModel):
    title: str = Field(min_length=1, max_length=20)
    priority: int = Field(ge=1, le=5)
    code: str = Field(pattern=r"^[A-Za-z0-9]+$")
    completed: bool = Field(default=False, description="할 일 완료 여부")
```

- **필수 / 선택 필드**: 기본값이 없으면 필수, 있으면 선택
- **타입 변환**: `"123"` → `123`, `"true"` → `True`, ISO 문자열/Unix timestamp → `datetime` 등 (단, `int` → `str`은 변환되지 않음)
- **`model_validate_json()`**: JSON 형식의 문자열을 바로 파싱해서 검증
- **`Field()`**: 타입 힌트만으로 표현할 수 없는 세부 제약 조건(길이, 범위, 정규식 등)
- **중첩 모델**: 모델 안에 모델(`author: User`), 리스트(`list[Todo]`), 딕셔너리(`dict[str, User]`), 여러 단계 중첩
- **커스텀 Validator**
  - `@field_validator("필드명")`: 단일 필드(또는 여러 필드에 재사용) 검증
  - `@model_validator(mode="before" | "after")`: 여러 필드를 함께 고려하는 검증 (예: 비밀번호 확인, 시작일 < 종료일)
- **`model_validate()` + `from_attributes=True`**: 딕셔너리뿐 아니라 일반 객체(ORM 객체)의 속성에서 값을 읽어 검증/변환

---

# Part 3. ORM — SQLAlchemy (`ORM1.ipynb`, `ORM2.ipynb`)

**ORM(Object-Relational Mapping)**: SQL이 아닌 파이썬 객체의 형태로 데이터베이스를 다룰 수 있게 해주는 기법입니다.
파이썬 클래스는 테이블, 클래스의 인스턴스는 테이블의 행(row)에 대응합니다.

```
FastAPI 코드 (Pydantic BaseModel로 검증)
        ↕
Session (ORM)    : [(1, "우유 사기", 0)] ↔ [Todo(id=1, title="우유 사기", completed=False)]
        ↕
Engine → Pool → Dialect → DBAPI → Database
```

### Engine
```python
from sqlalchemy import create_engine

# dialect+driver://username:password@host:port/database
engine = create_engine("sqlite:///:memory:", echo=True)   # 메모리 DB
engine = create_engine("sqlite:///todos.db")              # 파일 DB
```
- **dialect**: 사용할 DB 종류(SQLite, PostgreSQL, MySQL 등)에 맞는 SQL로 변환
- **pool**: 커넥션 재사용 / **DBAPI**: 실제 DB와 통신하는 드라이버 (SQLite 기본값 `pysqlite`)
- `echo=True`: 실행되는 SQL 문 출력, `echo="debug"`: 조회 결과 행까지 출력

### 트랜잭션 (Connection)
| 방식 | 종류 | 동작 |
|---|---|---|
| `with engine.connect() as conn:` | 명시적 트랜잭션 | `conn.commit()`을 직접 호출, 안 하면 자동 ROLLBACK |
| `with engine.begin() as conn:` | 암묵적 트랜잭션 | 정상 종료 시 자동 COMMIT, 예외 시 자동 ROLLBACK |

```python
from sqlalchemy import text

with engine.begin() as conn:
    conn.execute(text("CREATE TABLE some_table (x int, y int)"))
    conn.execute(text("INSERT INTO some_table (x, y) VALUES (:x, :y)"),
                 [{"x": 1, "y": 1}, {"x": 2, "y": 4}])

with engine.connect() as conn:
    for row in conn.execute(text("SELECT x, y FROM some_table")):
        print(row.x, row.y)          # 인덱스(row[0]), 속성(row.x), mapping(row._mapping) 방식 모두 가능
```

### Session
- SQL 문을 직접 다룰 때는 **Connection**, ORM 방식으로 다룰 때는 **Session**을 사용
- `with Session(engine) as session:` → `session.add()`, `session.execute()` 후 `session.commit()`
- `with session.begin():` → 블록 종료 시 자동 commit/rollback
- **Unit of Work**: 객체 변경 사항을 모아 두었다가 `commit()` 시점에 SQL(INSERT/UPDATE/DELETE)로 한 번에 반영

### Session 생성 방법 (`ORM2.ipynb`)
```python
from sqlalchemy.orm import Session, sessionmaker

session = Session(engine)                # 1. 직접 생성 → 사용 후 session.close()

SessionLocal = sessionmaker(bind=engine) # 2. Session을 찍어내는 팩토리 (설정을 한 번만 지정)
session = SessionLocal()

with Session(engine) as session:         # 3. 컨텍스트 매니저 → 블록 종료 시 Connection을 Pool에 반납
    ...
```
- `close()`: Connection을 Pool에 반환하고, commit하지 않은 작업은 ROLLBACK

### 객체 상태 관리 (State Management)
Session은 객체의 변화를 바로 DB에 반영하지 않고 내부 목록에 기록해 두었다가 **flush / commit** 시점에 반영합니다.

| 목록 | 추가되는 시점 |
|---|---|
| `session.new` | `session.add()`, `session.add_all()` |
| `session.dirty` | identity_map에 있는 객체의 속성 변경 |
| `session.deleted` | `session.delete()` |
| `session.identity_map` | commit된 객체, 조회(`session.query(...).first()`)한 객체 |

```
Create : add()       → session.new     → commit → identity_map
Update : 속성 변경    → session.dirty   → commit → identity_map
Delete : delete()    → session.deleted → commit → 목록에서 제거
```
- **flush**: SQL을 DB로 전송 (rollback으로 취소 가능) / **commit**: flush 후 최종 확정 (취소 불가)
- Create / Update / Delete는 `commit()`이 필요하고, Read는 필요 없음

### 모델 정의 — `declarative_base`
```python
from sqlalchemy import Column, Integer, String
from sqlalchemy.orm import declarative_base

Base = declarative_base()

class Todo(Base):
    __tablename__ = "todos"
    id = Column(Integer, primary_key=True)
    title = Column(String)

Base.metadata.create_all(engine)    # Base에 등록된 모든 테이블을 한 번에 생성
```
- `Base.metadata.tables`: `Base`를 상속한 모델(테이블)이 자동으로 등록되는 장부

### ORM ↔ Pydantic 연결
```python
from pydantic import BaseModel, ConfigDict

class TodoOut(BaseModel):
    id: int
    title: str
    completed: bool
    model_config = ConfigDict(from_attributes=True)

TodoOut.model_validate(orm_todo)    # ORM 객체 → 응답용 BaseModel로 검증/변환
```

---

# Part 4. 요청 body와 응답 모델 (`10주차~/main5.py`, `main6.py`)

### 함수 파라미터 값은 어디서 오는가?
| 조건 | 값을 가져오는 곳 |
|---|---|
| 경로에 `{이름}`이 있음 | **경로 파라미터** (URL 경로) |
| 단순 타입 (`int`, `str`, `bool` …) | **쿼리 파라미터** (`?key=value`) |
| `BaseModel`을 상속한 타입 | **요청 body** (JSON) |

### main5.py — BaseModel로 body 받기
```python
class TodoCreate(BaseModel):
    title: str
    completed: bool

@app.post("/todos")
def create_todo(todo: TodoCreate):          # body(JSON) → 검증/변환 → TodoCreate 인스턴스
    ...

@app.put("/todos/{id}")
def update_todo(id: int, todo: TodoCreate): # id는 경로, todo는 body
    ...
```

### main6.py — 응답 검증, 상태 코드, 예외
```python
@app.get("/todos/{id}", response_model=TodoOut)
def get_todo(id: int):
    ...
    raise HTTPException(status_code=404, detail="찾을 수 없습니다")

@app.post("/todos", response_model=TodoOut, status_code=status.HTTP_201_CREATED)
def create_todo(todo: TodoCreate): ...      # 요청 검증 + 응답 검증

@app.delete("/todos/{id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_todo(id: int): ...               # 응답 body 없음
```
- **`response_model`**: 응답 데이터를 BaseModel 기준으로 검증 → 통과한 뒤 JSON으로 **직렬화(serialization)**
- 요청용 모델(`TodoCreate`)과 응답용 모델(`TodoOut`)을 분리해서 사용
- 상태 코드: `200 OK`, `201 Created`(생성 성공), `204 No Content`(성공, body 없음), `404 Not Found`, `422`(검증 실패)

---

# Part 5. 의존성 주입 — Dependency Injection

### main9.py — `Depends()` 기본
```python
def pagination_params(skip: int = 0, limit: int = 10):
    return {"skip": skip, "limit": limit}

@app.get("/todos2")
def get_todos2(pagination: dict = Depends(pagination_params)):   # 함수 객체를 전달 (호출 X)
    return todos[pagination["skip"] : pagination["skip"] + pagination["limit"]]
```
- 여러 라우트에서 반복되는 파라미터 처리(페이지네이션 등)를 의존성 함수 하나로 재사용
- FastAPI가 요청마다 의존성 함수를 실행하고, 그 반환값을 파라미터에 주입

### main11.py — Sub-dependency와 캐싱
```python
def get_completed_filter(completed: bool | None = None): ...

def get_filtered_todos(completed = Depends(get_completed_filter), keyword: str | None = None): ...

@app.get("/todos")
def get_todos(filtered: list = Depends(get_filtered_todos)): ...   # A → B → C 의존성 체인
```
- **sub-dependency**: 의존성이 또 다른 의존성을 필요로 하는 구조 (dependency chain)
- **캐싱**: 한 요청 안에서 같은 의존성은 한 번만 실행됨 (`use_cache=True`가 기본값)
- **`Depends(..., use_cache=False)`**: 매번 새로 실행 (랜덤 값, request ID 발급, 카운터 등)

### yield13.ipynb — 제너레이터와 예외 흐름
- `yield`가 있는 함수를 호출하면 실행되지 않고 **제너레이터 객체**가 반환됨
- `next(gen)`: 다음 `yield`까지 실행하고 멈춤 / `for` 문은 `StopIteration`까지 자동으로 `next()` 호출
- `raise`는 호출 스택을 거슬러 올라가며 처리할 `except`를 찾음, `except` 안의 `raise`는 예외를 바깥으로 다시 전달
- **`gen.throw(예외)`**: 멈춰 있는 `yield` 지점에서 예외가 발생한 것처럼 처리

### main14.py — yield를 사용하는 의존성
```python
def get_log_file():
    f = open("access.log", "a")
    try:
        yield f          # 라우트 함수에 주입되는 값
    finally:
        f.close()        # 응답 이후 정리 코드 실행

@app.get("/todos")
def get_todos(log_file=Depends(get_log_file)):
    log_file.write("GET /todos 요청 처리\n")
```
- FastAPI가 내부적으로 `next()`를 호출: 주입 시점에 `yield`까지 실행 → 응답 후 `yield` 이후(정리 코드) 실행
- 라우트 함수에서 예외 발생 → FastAPI가 의존성의 `yield` 지점으로 `throw()` → `except` → `finally`
- 일반 예외(`ValueError`)는 **500 Internal Server Error**로 응답 → `except`에서 `HTTPException(400, ...)`으로 바꿔서 던지면 클라이언트에게 구체적인 에러 전달
- 여러 yield 의존성이 체인을 이루면 준비는 A → B 순서, **정리(finally)는 역순(B → A)**

---

# Part 6. 종합 예제 — FastAPI + SQLAlchemy + Pydantic (`main15.py`)

지금까지 배운 내용을 합쳐 **SQLite 파일 DB(`todos.db`)에 저장하는 Todo CRUD API**를 만듭니다.

```bash
uvicorn main15:app --reload
```

```python
engine = create_engine("sqlite:///./todos.db", connect_args={"check_same_thread": False})
SessionLocal = sessionmaker(bind=engine)

def get_db():                    # yield 의존성으로 요청마다 Session 생성/정리
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

@app.post("/todos", response_model=TodoOut, status_code=status.HTTP_201_CREATED)
def create_todo(todo: TodoCreate, db: Session = Depends(get_db)):
    new_todo = Todo(title=todo.title, completed=todo.completed)
    db.add(new_todo)
    db.commit()
    db.refresh(new_todo)         # DB에서 생성된 id 등을 다시 읽음
    return new_todo              # ORM 객체 → TodoOut(from_attributes=True)으로 검증
```

| 메서드 | 경로 | 파라미터 출처 | 성공 / 실패 응답 |
|---|---|---|---|
| GET | `/todos?completed=` | 쿼리 + `Depends(get_db)` | 200 |
| GET | `/todos/{id}` | 경로 + `Depends(get_db)` | 200 / 404 |
| POST | `/todos` | body + `Depends(get_db)` | 201 / 422 |
| PUT | `/todos/{id}` | 경로 + body + `Depends(get_db)` | 200 / 404 |
| DELETE | `/todos/{id}` | 경로 + `Depends(get_db)` | 204 / 404 |

- 요청 함수의 파라미터를 채우는 네 가지 방법: **`Depends()` / 경로 파라미터 / 쿼리 파라미터 / 요청 body**
- `check_same_thread=False`: FastAPI는 여러 스레드에서 요청을 처리하므로 SQLite의 스레드 제한을 해제

---

# Part 7. AWS 기초 (12주차)

`12주차/` 폴더에 AWS 기초 강의 자료(PDF)와 AWS 계정 MFA 설정 안내 링크가 정리되어 있습니다.

---

## 🧪 테스트

- `Part1.http`: Part 1(`main1.py` ~ `main4.py`) 요청 예시
- `Part2.http`: Part 6(`main15.py`) CRUD 요청 예시 (정상 요청 + 404/422 에러 케이스)

VS Code의 REST Client 확장 등으로 바로 실행해볼 수 있습니다.

---

## 📚 참고 개념 정리

- **path operation** = path operation decorator(`@app.get(...)`) + path operation function(`def root():`)
- **라우팅(routing)**: 요청을 함수로 연결하는 동작
- **ASGI**: 파이썬 웹 서버(uvicorn)와 웹 애플리케이션(FastAPI) 사이의 통신 규약
- **경로 파라미터 vs 쿼리 파라미터**: 경로 파라미터는 데코레이터 경로(`/todos/{id}`)에 표시, 쿼리 파라미터는 함수 인자로만 전달(`?key=value`)
- **Pydantic**: 타입 힌트를 기준으로 런타임에 데이터를 검증/변환하는 라이브러리
- **ORM**: 클래스 ↔ 테이블, 인스턴스 ↔ 행(row)을 매핑하여 SQL 대신 파이썬 객체로 DB를 다루는 기법
- **트랜잭션**: 모두 성공하거나 모두 실패하는 SQL 묶음 (COMMIT / ROLLBACK)
- **직렬화(serialization)**: 파이썬 객체를 응답용 JSON 문자열로 바꾸는 과정
- **의존성 주입(DI)**: 라우트 함수가 필요한 값을 `Depends()`로 선언하면 FastAPI가 대신 실행해서 넣어주는 방식
- **제너레이터**: `yield`로 실행을 멈췄다가 `next()`로 이어서 실행하는 함수 객체
