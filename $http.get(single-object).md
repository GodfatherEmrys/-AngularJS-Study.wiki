GET 메소드로 단일 객체를 가져와야할 때가 있습니다.

단일 객체만을 가져와야할 때에는 REST 방식에 따라 url이 다음과 같은 구조를 가지게 됩니다.

~~~
http://localhost:10000/todolist/:id
(         URL        )/(Collection)/(id)/
~~~

여기에서 ':id'는 id가 들어가게 될 자리를 의미합니다.
데이터베이스에 저장되어 있는 객체의 id값을 보내면 그 id에 맞는 객체를 찾아 REST 서버에서 그 객체를 불러옵니다.

다음은 GET 메소드를 활용하여 단일 객체를 가져오는 코드입니다.

~~~javascript
$http({
    method: "GET",
    url: "http://localhost:10000/todolist" + "/" + ":id" /* @id: todo.id */
}).then(function successCallback(response){

    /* data process */

}, function errorCallback(err){

    /* Error Log or Some process */
    console.log(err);

});
~~~

여기에서와 앞서와 마찬가지로 response.data에 단일객체 값이 온것을 확인할 수 있습니다.