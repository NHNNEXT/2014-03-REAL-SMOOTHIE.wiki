### Private Instance
  - _ajaxInstance
  - _request

### Public Methed
  - GET : GET 방식의 응답요청 처리
```
GET: function (config) {
		config.method = "GET";
		this._exec(config);
	}
```
  - POST : POST 방식의 응답요청 처리
```
POST: function (config) {
		config.method = "POST";
		config.headers = {
				"Content-Type": "application/x-www-form-urlencoded"
		};
		this._exec(config);
	}
```

### Private Method
  - ctor
  - _init
  - _responseData
  - _error
  - _load
  - _exec
  - getInstance


