# Rest Api를 지원하는 Spring 기반의 백엔드에서 Pagination 기능을 제공하는 방법 정리

* Rest Api라고 했지만 Hateoas는 적용하지 않는 방향 위주입니다. (혹평하자면 JSON over HTTP API)

## 목차
* [Pagination이란](#pagination이란)
* [Rest API에서의 Pagination 요구사항](#rest-api에서의-pagination-요구사항)
* [Spring에서의 구현법](#Spring에서의-구현법)

## Pagination이란

1. 전체 데이터의 목록을 얻어오는 요구사항(ex: 최신글 목록) 등의 경우 크기가 클 수 있으므로 부분적으로 요청, 전달, 표시하는 방식을 말함

2. 요청 시에 `시작위치(offset)`, `한 번에 요청할 갯수(limit)`를 전달하게 되고 서버는 그에 해당하는 데이터를 반환한다.

## Rest API에서의 Pagination 요구사항

1. Pagination의 특성상 UI 요구사항으로 `prev`, `next`가 존재하기 때문에 단순히 List만 제공할 게 아니라, 최소한 해당 action이 가능한 지 판단할 수 있는 정보를 제공해야 한다. 

2. 가장 최소한의 정보는 `currentPageNumber`, `totalPageNumber`이다.

## Spring에서의 구현법

1. Spring-Data-Jpa 조차 사용하지 않는 경우, Pagination은 완전히 수동으로 구현해야 한다. `Page<T>`와 같은 DTO를 직접 정의해야 한다. 다음은 DTO로 필요한 최소한의 필드이다. `SELECT COUNT`도 해야하기 때문에 `Repository`에서 구현하는 게 맞을 것 같다.
    * `content` : `List<T>`
    * `currentPage` : `int`
    * `totalPage` : `int`

2. Spring-Data-Rest를 사용하여 HATEOAS를 지원하는 경우: 기본 지원

3. Spring-Data-Rest의 일부 객체만 사용하는 경우: `PagedResources`만 활용

    1. Spring-Data-JPA에서는 `Pageable` 객체를 제공하는데 `page`, `size`, `sort`를 담는 DTO라고 생각하면 되고, `JpaRepository`에서 `findAll(Pageable pageable)` 메소드를 기본 지원하고 또한 `findByXXX`에도 추가 criteria로 사용할 수 있으므로, 사용하는 것이 매우 유리하다.

    2. Spring-Data-Jpa를 사용하는 경우 (1) : Page를 그대로 반환
        
        아래는 Controller 예시이다.

        ```java
        @GetMapping
        public Page<User> getPagedList(@PageableDefault Pageable page) {
            return repo.findAll(page);
        }
        ```

        JSON 응답은 아래와 같다.

        ```js
        {
            "content": [
                {
                    "id": 4,
                    "idForLogin": "hello",
                    "pw": "world"
                }
            ],
            "pageable": {
                "sort": {
                    "sorted": false,
                    "unsorted": true,
                    "empty": true
                },
                "offset": 0,
                "pageNumber": 0,
                "pageSize": 10,
                "paged": true,
                "unpaged": false
            },
            "totalElements": 1,
            "totalPages": 1,
            "last": true,
            "number": 0,
            "size": 10,
            "sort": {
                "sorted": false,
                "unsorted": true,
                "empty": true
            },
            "first": true,
            "numberOfElements": 1,
            "empty": false
        }
        ```

    3. Spring-Data-Jpa를 사용하는 경우 (2): PagedResource 반환 (메타데이터를 직접 생성)

        아래는 Controller 예제 코드이다.

        ```java
        @GetMapping
        public PagedResources<User> getPagedList(@PageableDefault Pageable page) {
            
            Page<User> users = repo.findAll(page);

            return new PagedResources<>(users.getContent(), new PageMetadata(
                users.getSize(), 
                users.getNumber(), 
                users.getTotalElements(), 
                users.getTotalPages()
            ));
        }
        ```

        JSON 응답은 아래와 같다. 다만 이때는 `_embedded`라는 key 내에 포함되어 전송되는 듯 하다.

        ```js
        {
            "_embedded": {
                "users": [
                    {
                        "idForLogin": "hello",
                        "pw": "world"
                    },
                    {
                        "idForLogin": "hello",
                        "pw": "world"
                    },
                    {
                        "idForLogin": "hello",
                        "pw": "world"
                    }
                ]
            },
            "page": {
                "size": 10,
                "totalElements": 3,
                "totalPages": 1,
                "number": 0
            }
        }
        ```