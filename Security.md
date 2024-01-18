## Security 적용 이유
- 도메인 특성상 판매자와 구매자가 나뉘어져 있고 이에 따른 API Endpoint 분리가 필요했습니다.
- 각 구매자의 정보는 다른 구매자는 알 수 없어야 합니다.
- 한 구매자가 다른 구매자의 이름으로 요청을 보낼 수 없어야 합니다.

종합적으로 인증, 인가가 필수로 필요한 도메인이 있었기에 Spring Security를 적용했습니다.

## Security 흐름도

### Login
![](https://github.com/smRt-Egg/BE-05-smRt-store/assets/85854384/6912044d-0c24-4297-920f-b44af8e05d66)

사용자가 ID, Password를 전달하여 로그인 요청을 보내면 Auth Controller는 요청에 대한 `AuthenticationManager`를 호출합니다.

호출된 `ProviderManager`는 `JwtAuthenticationProvider`에 요청을 전달하고 요청에 대한 처리는 위의 Flow Chart대로 진행됩니다.

진행결과가 사용자에게 반환됨으로써 로그인 성공시 Acccess Token, Refresh Token, Refresh Token Expiry Date가 전달되고 실패시 예외 메시지가 전달됩니다.


### API Request
![](https://github.com/smRt-Egg/BE-05-smRt-store/assets/85854384/2815ad2a-b32a-4593-a295-41969bed7b57)

사용자가 EndPoint 요청에 대해 Access Token과 Request Data를 전달하면 Security Filter Chain중 `JwtAuthenticationFilter`에서 검증이 이루어집니다.

`JwtAuthenticationFilter`는 Access Token 검증을 거쳐 사용자의 요청이 정상적인지 검증합니다.

검증이 완료된 사용자의 경우 정상적으로 EndPoint에 접근하여 결과를 확인할 수 있습니다.

검증이 완료되지 않은 사용자의 경우 예외 메시지가 전달됩니다.
