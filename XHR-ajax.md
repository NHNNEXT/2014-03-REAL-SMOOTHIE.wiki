### Private Instance
  - _ajaxInstance
  - _request

### Public Methed
  - GET
     GET 방식의 응답요청 처리
```
GET: function (config) {
		config.method = "GET";
		this._exec(config);
	}
```
```
config.medthod - request의 메소드 값
```
  - POST

### Private Method
  - ctor
  - _init
  - _responseData
  - _error
  - _load
  - _exec
  - getInstance


