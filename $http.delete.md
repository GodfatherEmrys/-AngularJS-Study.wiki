## DELETE

DELETE 메소드 또한 어떤 객체를 삭제한다는 것을 REST 서버에 알려야 하기 때문에 그 객체의 주소를 특정시켜줄 필요가 있습니다.
이는 단일 객체를 가져오는 GET 방식과 유사합니다.

다음은 DELETE 메소드를 통해 데이터베이스에 있는 단일 객체를 삭제하는 코드입니다.

~~~javascript
http({
    method: "DELETE",
    url: "http://localhost:10000/todolist/:id" /* @id: todo.id */
}).then(function successCallback(){

    /* process after delete */

}, function errorCallback(err){

    /* Error Log or Some process */
    console.log(err);

});
~~~

현재, DELETE의 경우 Deployd의 REST API 설정에 따라서 반환값이 존재하지 않습니다.
삭제가 성공하고 나면 실행할 프로세스만을 결정해주면 됩니다.