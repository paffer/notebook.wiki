‘public class TestFunction {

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
	
}’

result：
‘10
100
’