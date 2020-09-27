- registerForm.jsp:
 registerForm.jsp은 loginForm.jsp을 참고하여 작성함. 폼의 style은 loginForm.jsp의 style에서 약간 변형하여 사용하였고, input 내용도 변형만 하여 작성함. radio 타입으로 둘 중 하나를 선택하는 성별에만 남자, 여자에 각각 “male”, “female” value 값을 주었음.

- registerSuccess.jsp:
 registerSuccess.jsp은 loginSuccess.jsp를 참고하여 작성함. 값을 가져오는 부분은 EL의${｝을 사용해서 간단히 함.

- DoRegister.java:
 DoRegister.java은 DoLogin.jsp을 참고하여 작성함. doPost 함수에서 먼저 Customer의 필드의 값을 request.getParameter()로 가져오게 하였고, 이 값들을 필드 값으로 초기화하는 Customer의 생성자를 생성하여 Customer 객체를 생성함. 그리고, CustomerService의 addCustomer()함수를 이용하여  Customer의 정보를 모두 저장함. 나머지는 DoLogin.jsp과 동일한 방식을 사용함.

 
코드를 모두 작성한 후 실행하였는데 registerSuccess.jsp와 loginSuccess.jsp에서 영어는 잘 출력되지만, 한글은 깨져서 출력됨을 알게 됨. 한글 깨짐 현상을 막기 위해 DoRegister.java와 DoLogin.jsp의 doPost 함수에 코드를 추가함. 
request.setCharacterEncoding("UTF-8");

