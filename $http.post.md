## POST

데이터를 가져오는 GET은 서버에서 가져올 데이터의 위치만 잡아주면 됩니다.
하지만 데이터를 전송하는 POST의 경우에는 서버로 보낼 데이터를 입력해야 합니다.

다음은 POST 메소드로 서버에 데이터를 전송하여 데이터베이스에 저장하게 하는 코드입니다.

~~~javascript
$http({
    method: "POST",
    url: "http://localhost:10000/todolist/",
    data: todo /* 미리 만들어진 todo라는 객체가 있다라고 가정하겠습니다. */
}).then(function successCallback(response) {

    /* data process */

}, function errorCallback(err) {

    /* Error Log or Some process */
    console.log(err);

});
~~~

이렇게 서버로 전송한 단일 객체는 Deployd의 REST API에 따라 데이터베이스에 저장이 된 후 다시 단일 객체가 응답에 담겨 반환됩니다.
다음 코드로 이를 확인해볼 수 있습니다.

~~~javascript
console.log(response.data);
~~~

