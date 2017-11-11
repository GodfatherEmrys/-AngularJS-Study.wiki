## GET

데이터를 가져올 때는 GET 메소드를 활용하여 서버에서 데이터를 가져옵니다.
다음 코드는 todolist 라는 todolist의 Collection 데이터를 모두 가져온다는 의미를 가집니다.

이때 then 이후에 오는 함수들은 익명함수로도 표현이 가능합니다.

또한 각 함수들은 필요에 따라 생략이 가능합니다.

다만, successCallback 함수와 errorCallback 함수의 순서는 반드시 지켜져야 하며 successCallback 함수가 생략된 상태에서 errorCallback 함수를 인자로 넣는 것은 안됩니다.

이름을 errorCallback 이라고 하더라도 successCallback 함수가 불러와 집니다.


~~~javascript
$http({
    method: "GET",
    url: "http://localhost:10000/todolist"
}).then(function successCallback(response){

    /* data process */

}, function errorCallback(err){

    /* Error Log or Some process */
    console.log(err);

});
~~~


이 코드를 실행하고 나면 처리되고 나서 응답이 successCallback 함수로 오게 됩니다.
이때, response를 콘솔로 찍어보면 필요한 응답 객체들은 

~~~javascript
response.data
~~~

에 저장되어 있음을 확인할 수 있습니다.
