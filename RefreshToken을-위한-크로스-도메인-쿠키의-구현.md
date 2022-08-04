## 문제점 
- 서버 측에서 클라이언트 측으로 httpOnly를 사용하여 Cookie를 전달하는 과정이 발생하는데, 이 때 쿠키가 전달되지 않는 현상이 발생했습니다. 

## 의사결정
- 서버와 프론트의 크로스 도메인으로 인한 CORS 문제와 cookie를 클라이언트에서 받아 사용할 수 있게 만드는 user credential문제가 있다는 사실을 확인하고 이를 적용하기로 했습니다. 
- 기존과는 다르게 CORS설정의 리소스가 클라이언트에서 설정함에 있어 CORS설정과 도메인설정에 초점을 맞췄습니다. 


## 문제해결
### [FE] 
 * Simple Request(단순요청)
     - 예비 요청을 보내지 않고 바로 서버에게 본 요청을 보낸 후, 서버가 이에 대한 응답의 헤더에 **`Access-Control-Allow-Origin`** 과 같은 값을 보내주면 그 때 브라우저가 CORS 정책 위반 여부를 검사하는 방식.
    - 모든 요청 `*`으로 지정할 수 있겠지만 Credentialed Request 의 설정을 `include`로 하게되면 `*`을 사용할 수 없습니다.
    - 따라서 설정은 `credentials  : include` 로 설정하여 모든 요청에 인증정보를 담게 했습니다. 
 * Credentialed Request
    - 기본적으로 브라우저가 제공하는 비동기 리소스 요청 API인 XMLHttpRequest 객체나 fetch API는 별도의 옵션 없이 브라우저의 쿠키 정보나 인증과 관련된 헤더를 함부로 요청에 담지 않습니다. 이때 요청에 인증과 관련된 정보를 담을 수 있게 해주는 옵션이 바로 credentials 옵션입니다.
    - 이 후 서버가 이 요청에 대한 응답을 할 때 응답 헤더의 `Access-Control-Allow-Origin `이라는 값에 사용하는 주소값을 지정해 리소스를 접근하는 허용된 출처를 정확히 밝혀주었습니다. 
 * HTTPS 도메인 설정
   - https의 설정이 클라이언트와 서버가 일치하지 않았던 점을 보완하였습니다.
```js
const api = axios.create({
  baseURL: "https://서버 주소/",
  headers: {
    "Access-Control-Allow-Origin": "https://서버 주소/",
    "content-type": "application/json;charset=UTF-8",
    accept: "application/json,",
  },
  withCredentials: true,
  credentials: "include",
});
```

### [BE]
- CORS의 ‘credential:true’와 크로스 도메인 간, cookie 정책이 ‘sameSite:’none’, secure:true’이기 때문에 서버와 클라이언트간 https를 통해 쿠키를 전달함

