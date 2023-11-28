`ReferenceError: Request is not defined`

request 모듈이 deprecated 되었고, node 버전을 업그레이드하면 오류가 고쳐졌다. 
이유를 자세히 모르겠지만 request 모듈을 핸들링하는 코드가 업그레이드한 버전에 들어가있는 것 같다.

아래와 같이 작성하면 디폴트 Node 버전이 변경된다. 
```bash
nvm alias default ${v.원하는 버전}
```