### Private Instance
  - _ajaxInstance :  Ajax 객체의 싱글톤을 위한 인스턴스

### Public Methed
  - getInstance : Ajax 객체를 싱글톤으로 사용하기 위한 메소드
```
Ajax.getInstance = function () {
	if (!this._ajaxInstance) {
		this._ajaxInstance = new Ajax();
		return this._ajaxInstance;
	} else {
		return this._ajaxInstance;
	}
	return null;
};
```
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
  - _responseData : 응답이 이상없으면 콜백함수에게 결과를 넘겨줌
```
	_responseData : function(request, callback) {
		if (request.readyState == 4 && (request.status >= 200 && request.status <= 207)) {			
			var response = request.responseText;
			callback(response);
		}
	}
```
  - _exec : request를 보내고 응답을 받아서 _responseData에게 보낸다.
    - url / method / callback / data / headerObj
```
	_exec : function (config) {
		var method = config.method,
		headerObj = config.headers || null,
		url = config.url,
		callback = config.callback;
		data = config.data || null;
		
		if (url == undefined) {
			cc.log("undefined url");
			return;
		}
		
		var request = cc.loader.getXMLHttpRequest();
		if (request == undefined) {
			cc.log("Unable to create request");
			return;
		}
		
		var request = cc.loader.getXMLHttpRequest();
		request.open(method, url, true);
		
		if (callback !== undefined) {
			request.onreadystatechange = function () {
				this._responseData(request, callback);
			}.bind(this);
		}

		request.send(data);
	}
```
