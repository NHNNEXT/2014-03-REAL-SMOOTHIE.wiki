### Private Instance
  - _ajaxInstance :  Ajax 객체의 싱글톤을 위한 인스턴스
  - _request : cc.loader.getXMLHttpRequest() 한번만 부르기위한 인스턴스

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
  - ctor : 생성자, 아직 딱히 하는일 없음
```
	ctor:function(){
		//this._super();	
	},
```
  - _init
  - _responseData
  - _error
  - _load
  - _exec
  - getInstance

