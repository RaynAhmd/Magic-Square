import java.util.Scanner;
public class MagicSquare {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int[][] m = new int[3][3];

        // Input
        for (int i = 0; i < 3; i++)
            for (int j = 0; j < 3; j++)
                m[i][j] = sc.nextInt();

        int sum = m[0][0] + m[0][1] + m[0][2];

        // Check rows & columns
        for (int i = 0; i < 3; i++) {
            if ((m[i][0] + m[i][1] + m[i][2] != sum) ||
                (m[0][i] + m[1][i] + m[2][i] != sum)) {
                System.out.println("Not Magic Square");
                return;
            }
        }

        // Check diagonals
        if (m[0][0] + m[1][1] + m[2][2] == sum &&
            m[0][2] + m[1][1] + m[2][0] == sum)
            System.out.println("Magic Square");
        else
            System.out.println("Not Magic Square");

        sc.close();
    }
}
