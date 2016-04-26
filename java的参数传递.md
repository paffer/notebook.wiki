`public class TestFunction {

	public static void function(Function fct1) {
		
		fct1.i = 100;
		fct1 = new Function();
		System.out.println(fct1.i);
	}
	
	public static void main(String args[]) {
		
		Function ft1 = new Function();
		ft1.i = 200;
		function(ft1);
		System.out.println(ft1.i);
		
	}
}

class Function {
	public int i = 10;
	
}`

result：
10
100



`public class TestFunction {

	public static void main(String args[]) {
		
		Function fct1 = new Function();
		fct1.i = 200;
		
		Function fct2 = new Function();
		fct2.i = 300;
		
		swap(fct1, fct2);

		System.out.println(fct1.i);
		System.out.println(fct2.i);

		
	}
	
	public static void swap(Function fct1, Function fct2) {
		Function fct = fct1;
		fct1 = fct2;
		fct2 = fct;
	}
}

class Function {
	public int i = 10;
	
}`

result：
‘
200
300
’

note：
java传递的都是值，基本类型是值，而其他传递的是地址的一个副本（地址不可以改变）