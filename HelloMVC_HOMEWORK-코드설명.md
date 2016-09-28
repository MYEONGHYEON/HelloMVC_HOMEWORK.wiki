Welcome to the HelloMVC_HOMEWORK wiki!

DoLogin.java 코드설명

CustomerService service = (CustomerService) CustomerService.getInstance() ;
		Customer customer = service.login(id,password); //customer의 id와 password를 가져온다
		request.setAttribute("customerList", customer); //customerList가 customer로 바뀐다 

		String page;
		
		if(customer == null){
			page="/view/loginFail.jsp"; // customer의 정보가 없으면 loginFail.jsp로 넘어간다
		request.setAttribute("id", id);
		}
		else{
			page="/view/loginSuccess.jsp";// customer의 정보가 있으면 loginSuccess.jsp로 넘어간다
		request.setAttribute("customer", customer);
		}
		RequestDispatcher dispatcher = request.getRequestDispatcher(page);
		dispatcher.forward(request, response);






DoRegister.java 코드설명

protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {

		String id = request.getParameter("id"); //각각의 개인정보들을 모두 불러온다
		String password = request.getParameter("password");
		String name = request.getParameter("name");
		String gender = request.getParameter("gender");
		String email = request.getParameter("email");

		// Perform business logic. Return a bean as a result.
		CustomerService service = (CustomerService) CustomerService.getInstance(); //CustomerService객체에 접근하기 위해 씀
	
		service.addCustomer(new Customer(id, password, name, gender, email)); //Customer의 추가를 위해 씀
		

		RequestDispatcher dispatcher = request.getRequestDispatcher("/index.jsp");
		dispatcher.forward(request, response);

	}




CustomerService.java 코드설명

public class CustomerService {

	private Map<String, Customer> customers;
	
	private static final CustomerService instance = new CustomerService(); //home.java등 다른 곳에서 CustomerService에 접근하기 위해 만들어 줌

	private CustomerService() {
		customers = new HashMap<String, Customer>();
	}
	
	public static CustomerService getInstance(){
		return instance;
	}
	
	public void addCustomer(Customer customer) { //Customer를 추가하기 위해 만들어 줌
		customers.put(customer.getId(), customer);
	}
	
	public Customer findCustomer(String id){
		if(id !=null)
			return (customers.get(id.toLowerCase()));
		else
			return null;
	}
	public Customer login(String id, String password){ //로그인을 하기 위해서 만들어줌
		try {
			customers.get(id.toLowerCase());
			return customers.get(id.toLowerCase());
		} catch(NullPointerException  e) {
			return null;
		}
		
	}
	
}



Customer.java코드설명

public class Customer { //교수님 이거 lombok으로 해서 간단히 하려 했는데 lombok설치까지 했는데 pom.xml에 도저히 추가가 안되서 그냥 다 썼습니다..... lombok은 안되는데 저는 genelate getter setter는 되더라구요....

	private String id;
	private String password;
	private String name;
	private String gender;
	private String email;
	
	public String getId() {
		return id;
	}
	public void setId(String id) {
		this.id = id;
	}
	public String getPassword() {
		return password;
	}
	public void setPassword(String password) {
		this.password = password;
	}
	public String getName() {
		return name;
	}
	public void setName(String name) {
		this.name = name;
	}
	public String getGender() {
		return gender;
	}
	public void setGender(String gender) {
		this.gender = gender;
	}
	public String getEmail() {
		return email;
	}
	public void setEmail(String email) {
		this.email = email;
	}
	
	public Customer(String id, String password, String name, String gender, String email) {
		super();
		this.id = id;
		this.password = password;
		this.name = name;
		this.gender = gender;
		this.email = email;
	}
	

}

이상입니다