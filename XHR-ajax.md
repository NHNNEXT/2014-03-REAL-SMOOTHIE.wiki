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
  - _init : getinstance에서 XMLHttpRequest를 생성하여 초기화함
```
	_init:function () {
		this._request= cc.loader.getXMLHttpRequest();
		return true;
	}
```
  - _responseData : 응답이 이상없으면 콜백함수에게 결과를 넘겨줌
```
	_responseData : function(request, callback) {
		if (request.readyState == 4 && (request.status >= 200 && request.status <= 207)) {			
			var response = request.responseText;
			callback(response);
		}
	}
```
  - _error : 에러시 에러메시지 응답해주는 아이, 아직 사용하지 않음
```
	_error : function(evt, request, failure, error) {
		// failure
		if (evt.detail !== undefined) {
			failure(evt.detail);
			return;
		}

		// error
		var responseObj = JSON.parse(request.responseText);
		error(responseObj);
	},
```
  - _load
  - _exec
  - getInstance

