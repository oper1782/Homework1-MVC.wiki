Welcome to the Homework1-MVC wiki!

이클립스 메이븐을 이용해서 회원가입과 로그인을 할수있는 프로젝트를 만들었다.
객체생성을 위한 Customer 클래스랑 그 객체를 저장 혹은 정보를 확인할수있는 CustomerService 클래스를 만들고
싱글톤이라는 패턴을 이용해서ex)private static final CustomerService instance = new CustomerService ();
다른곳에서 객체를 생성못하게 함과 동시에 한곳에 데이터를 저장할수 있게 하였고addCustomer(customer);함수를 구현하여 Customer 객체를 따로 만든후에 CustomerService 에 저장을 하는 방식으로 만들었다.
