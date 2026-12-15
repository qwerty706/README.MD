import java.io.*;

public class Quiz {
    public static void main(String[] args) throws IOException {

        System.out.println("Enter your text :");

        FileOutputStream out = new FileOutputStream("mytext.txt");

      
        int ch;
        while ((ch = System.in.read()) != '\n' && ch != -1) {
            out.write(ch); 
        }
        out.close(); 
        FileInputStream in = new FileInputStream("mytext.txt");
        
        int c;
        while ((c = in.read()) != -1) {
            System.out.print((char) c);
        }
        in.close();
    }
}