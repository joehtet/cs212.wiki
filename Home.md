Welcome to the cs212 wiki!
import java.util.Scanner;

//input can be floating 

public class Homework1 {
	
	public static String stars(int n) {
		String star = "*";
		
		String result = "";
		for (int i=0; i<n; i++) {
			result += star;
		}
		
		return result;
	}
	
    public static void main(String args[]) {
    	
        int input[] = new int[5];
        Scanner sc = new Scanner(System.in);
        
        for(int i=0; i<5; i++) {
            System.out.println("Enter today's sales for store " + (i+1) + ":");
            input[i] = sc.nextInt();
        }
        
        sc.close();
        
        System.out.println("SALES BAR CHART");
        
        for(int i=0; i<5; i++) {
        	System.out.println("Store " + (i+1) + ":" + stars(input[i]));
        }
    }
}