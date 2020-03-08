Welcome to the 006814 wiki!

# hamcrest 에러 발생

프로젝트를 import 후에 test 코드를 돌리면 에러가 발생

~~~java
java.lang.NoClassDefFoundError: org/hamcrest/SelfDescribing
~~~

intellij 에서 eclipse 프로젝트를 import 하는 방식으로 진행하였음. 위의 에러가 발생해서 

https://search.maven.org/search?q=g:org.hamcrest

해당 페이지에서 hamcrest 을 다운로드 받고 classpath 에 추가하는 방식으로 해결함