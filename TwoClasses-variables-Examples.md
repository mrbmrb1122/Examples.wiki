public class Class1 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub

		Class2 test=new Class2();
	    test.M1();
		System.out.println(test.age);
		System.out.println(test.name);
		
	}

}

public class Class2 
{

	int age;
	String name;
	
	public void M1(){
		age=20;
		name="Madhu";
		
	}
}
