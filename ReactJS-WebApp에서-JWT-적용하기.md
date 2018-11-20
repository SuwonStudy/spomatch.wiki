# ReactJS WebApp에서 JWT 적용하기

* 이 글은 발행된 토큰을 Authentication 서버에서 blacklist 혹은 만료시키는 기능이 없음을 가정으로 합니다.

## 목차
* [JWT의 Lifecycle 및 소개](#jwt의-lifecycle-및-소개)
    * [JWT의 소개](#jwt의-소개)
    * [JWT의 Lifecycle](#jwt의-lifecycle)
* [React에서의 구현법](#react에서의-구현법)

## JWT의 Lifecycle 및 소개

1. JWT 소개 (요약)
    - `JSON Web Token`의 약자로 여러 가지 토큰의 방식 중의 하나이다.
    - JWT는 토큰의 종류 중 '구조화된 토큰'이다. `stateless`가 가능하다. 그래서 `REST API`와 같이 잘 쓰인다.
    - JWT는 2~3개의 JSON 형태를 `.`으로 구분한 문자열들로 구성되는데, `Header`, `Payload`, `Signature(Optional)`이다.
    - JWT에는 `claim`이라는 개념이 있다. JWT의 `payload`에 담기는 key를 claim이라고 하는데, `등록된 클레임`, `공개 클레임`, `비공개 클레임`으로 구분된다. 등록된 클레임은 `IANA`에 등록된 이름으로, 표준 속성이라고 생각하면 되고, 공개 클레임은 미리 정의된 이름으로 충돌을 피하는 것이 권고되는 이름이다. 비공개 클레임은 사용자 입장에서 마음대로 정의하고 사용하는 claim을 뜻한다.

2. JWT 소개 (전체)
    - `JSON Web Token`의 약자로 여러 가지 토큰의 방식 중의 하나이다. `OAuth` 토큰으로도 사용할 수 있어 종종 혼동된다.
    - JWT를 OAuth의 토큰으로 사용할 순 있지만 JWT를 사용한다고 해서 OAuth를 적용하는 것은 아니다.
    - JWT는 토큰의 종류 중 '구조화된 토큰'이다. '구조화된 토큰'이란 DB에서 토큰에 대응하는 정보를 찾는 게 아닌 토큰 안에 필요한 정보가 모두 담겨 있는 것을 말한다. 즉, `stateless`가 가능하다. 그래서 `REST API`와 같이 잘 쓰인다.
    - JWT는 2~3개의 JSON 형태를 `.`으로 구분한 문자열들로 구성되는데, `Header`, `Payload`, `Signature(Optional)`이다.
    - Signature가 선택적인데, Sigature는 서명 정보를 담는 부분이며 없을 시에 변조를 막을 수 없어 사실상 필수이다.
    - JWT는 signature 부분을 제외한 곳을 base64로 암호화/복호화하게 되는데 이는 URL, HTTP 헤더의 제한된 문자집합 때문이다.
    - 또한 base64로 복호화한다면 누구나 토큰의 내용을 알 수 있다. (물론, HTTPS를 적용하면 '누구나'는 서버와 클라이언트 뿐이겠지만)
    - JWT의 서명과 암호화를 담당하는 부분을 `JOSE(JSON Object Signing and Encryption)`이라고 하는데, 각각은 `JWS`, `JWE`, `JWK`로 나뉜다. 이 부분은 간단하게 정리할 수 있지만 너무 길어져서 다른 글에 정리하도록 하겠다.
    - JWT에는 `claim`이라는 개념이 있다. JWT의 `payload`에 담기는 key를 claim이라고 하는데, `등록된 클레임`, `공개 클레임`, `비공개 클레임`으로 구분된다. 등록된 클레임은 `IANA`에 등록된 이름으로, 표준 속성이라고 생각하면 되고, 공개 클레임은 미리 정의된 이름으로 충돌을 피하는 것이 권고되는 이름이다. 비공개 클레임은 사용자 입장에서 마음대로 정의하고 사용하는 claim을 뜻한다.
    - 사용 시 주의사항: Traffic에 영향을 미치므로 짧아야 좋고, TLS는 사실상 필수이다. 사용자 본인 대상으로도 보안이 필요하면 `JWE`를 사용하면 되고, OAuth를 따라 `Resource Server`, `Authentication Server`로 나뉘는 경우 서명(`JWS`) 방식을 `RSA256` 등의 비대칭키로 가져가는 것이 좋다.

2. JWT의 Lifecycle (Simple Ver)
    - JWT는 만료시간이 있고, Refresh 과정이 있기 때문에 그 Lifecycle이 조금 복잡하다.
    - 크게 `접속 시 검증`과 `요청 전 검증`으로 나뉘고, 공통적으로 `Refresh 과정`을 거치게 된다.
    - 접속 시 검증 시나리오 
        1. 사용자가 접속한다.
            1. 기존에 토큰이 있는 경우 
                1. Access Token의 만료기간을 확인한다.
                    1. 만료되지 않은 경우, **END**
                    2. 만료된 경우, **REFRESH**
            2. 기존에 토큰이 없는 경우
                1. 사용자는 로그인을 해야 한다. 로그인 시에는 `로그인 과정`으로 넘어간다.
                2. 로그인 성공 시 `Access Token`과 `Refresh Token`을 서버로부터 받고 사용한다.
    - 요청 전 검증 시나리오
        1. API 요청을 날리게 될 때 Access Token을 사용하게 된다. 
        2. 요청 전, Access Token의 만료 여부를 확인한다.
            1. Access Token이 만료되지 않은 경우
                1. 만료되지 않은 경우, **END**
                2. 만료된 경우, **REFRESH**
        3. 정상적인 Access Token으로 API 요청을 수행한다.
    - Refresh 과정
        1. Refresh Token으로 Access Token을 재발행 요청한다.
            1. Refresh Token이 만료된 경우, **LOGOUT**
            2. 만료되지 않은 경우, 정상 Access Token을 저장한다. **END**

## React에서의 구현법

* Redux, Axios를 사용하는 것을 전제로 함

### 접속 시 검증

1. `Redux Store`를 초기화할 때(새 탭을 여는 등의 행위를 하는 경우, `index.js`가 시작되므로 그 곳에서 수행) `localstorage` 등에서 값을 가져와 유효성을 확인해 로그인 여부를 결정해야 한다.
2. 아래는 `redux-react-session` 라이브러리를 활용해 구현한 예제이다.

    ```js
    const store = createStore(...);

    // redux-session의 설정 객체
    const sessionServiceOptions = {
      refreshOnCheckAuth: false, 
      redirectPath: '/',
      driver: 'LOCALSTORAGE',
      validateSession // access token의 유효성 검사 함수
    };

    // 
    sessionService.initSessionService(store, sessionServiceOptions)
      .then(() => console.log('[sessionService] LOAD successful!'))
      .catch(() => console.log('[sessionService] LOAD failed!'));

    ReactDOM.render(...);
    ```

    아래는 위 코드에서 사용된 함수들이다. (참고용)

    ```js
    /**
     * 세션 값을 검증하는 함수이다.
     * 최초 로딩 시 저장되어있던 세션을 불러올 때 호출된다.
     * 
     * @param {object} session 현재 세션에 저장되어있는 객체
     * @returns {boolean | Promise} 세션 값이 정상적인지 여부를 반환한다.
     */
    export const validateSession = ({ accessToken, refreshToken }) => {

      const { exp: accessTokenExp } = decodeJwt(accessToken);
      const { exp: refreshTokenExp } = decodeJwt(refreshToken);

      const currentTime = Date.now().valueOf() / 1000;
      const accessTokenExpired = accessTokenExp < currentTime;
      const refreshTokenExpired = refreshTokenExp < currentTime;

      console.log('validateSession: ', accessTokenExpired, refreshTokenExpired);

      // Access Token이 만료되지 않았으므로 그대로 사용
      if (!accessTokenExpired) {
        console.log('accessToken is not expired');
        setAccessTokenForAuthorizationHeader(accessToken);
        return true;
      }

      console.log('accessToken is expired');

      // Refresh Token이 만료된 시점에서 Access Token이 만료되지 않았을 리 없음
      if (refreshTokenExpired) {
        console.log('refreshToken is expired');
        return false;
      }

      console.log('refreshToken is not expired');

      // Refresh Token으로 갱신해야 함
      return tryRefresh(refreshToken)
        .then(data => {
          sessionService.deleteSession()
            .then(() => {
              sessionService.saveSession(data)
                .then(() => sessionService.saveUser(data))
                .then(() => { console.log('saveUser succeded'); return true; })
                .catch(() => { return false; });
            });
        }).catch(() => { return false; });
    };

    const tryRefresh = refreshToken => {

      console.log('trying to refresh...');

      const formData = new FormData();
      formData.append('token', refreshToken);

      const ROOT_URL = 'http://localhost:8080';

      return new Promise((resolve, reject) => {

        console.log('about to send axios post');

        axios.post(`${ROOT_URL}/refresh`, formData, {
          headers: {
            'Content-Type': 'multipart/form-data',
          }
        })
          .then(({ status, data }) => {
            console.log('POST /refresh ----> status:', status, ', data: ', data);
            if (status === 200) {
              setAccessTokenForAuthorizationHeader(data.accessToken);
              resolve(data);
            } else {
              reject();
            }
          })
          .catch(() => reject());
      });
    };
    ```

### 요청 전 검증

1. [Axios의 Interceptor](https://github.com/axios/axios#interceptors)를 통해 `Request` 전에 token을 검증하고, 만약 invalid한 토큰인 경우 refresh 과정을 수행한다.

2. Interceptor는 Request / Response 전후에 실행되는 것으로 각각 등록할 수 있는데, (아마 개수는 상관 없을 듯) 양식은 아래와 같다.

    ```js
    // Request 인터셉터 등록
    axios.interceptors.request.use(config => {
        // Request 보내기 전에 수행됨
        // config 자체에는 request의 정보가 다 들어있음. url, headers, data 등
        // 여기서 token을 체크하려면 Redux를 직접 
        return config;
      }, error => {
        // Request 수행 중 오류 발생 시 수행됨
        return Promise.reject(error);
      }
    );

    // Response 인터셉터 등록
    axios.interceptors.response.use(function (response) {
        // 정상적인 Response가 도착한 이후 수행됨
        return response;
      }, function (error) {
        // Response가 Error인 경우 수행됨
        return Promise.reject(error);
      }
    );
    ```
