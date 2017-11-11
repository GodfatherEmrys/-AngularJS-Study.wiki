## PUT

PUT은 CRUD(Create, Read, Update, Delete) 방식에서 Update를 가리키는 메소드입니다.
어떤 객체를 업데이트하기 위해서는 그 객체가 저장된 REST 서버의 URL과 업데이트 된 객체를 REST 서버로 전달해줘야 합니다.

다음은 PUT 메소드를 활용하여 REST 서버에 있는 객체를 업데이트 하는 코드입니다.

~~~javascript
$http({
    method: "PUT",
    url: "http://localhost:10000/todolist/:id", /* @id: todo.id */
    data: todo
}).then(function successCallback(response) {

   /* data process */ 

}, function errorCallback(err) {

    /* Error Log or Some process */
    console.log(err);

});
~~~