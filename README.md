# java-test-0001-final-13382-girish
Final Project Assignment - This repository contains the complete final project code and documentation.
public class Pattern {
    public static void main(String[] args) {

        int n = 5;

        // Upper part
        for (int i = 1; i <= n; i++) {

            // spaces
            for (int j = i; j < n; j++) {
                System.out.print(" ");
            }

            // stars and spaces
            for (int j = 1; j <= (2 * i - 1); j++) {

                if (j == 1 || j == (2 * i - 1)) {
                    System.out.print("*");
                } else {
                    System.out.print(" ");
                }
            }

            System.out.println();
        }

        for (int i = n - 1; i >= 1; i--) {

            // spaces
            for (int j = n; j > i; j--) {
                System.out.print(" ");
            }
            for (int j = 1; j <= (2 * i - 1); j++) {

                if (j == 1 || j == (2 * i - 1)) {
                    System.out.print("*");
                } else {
                    System.out.print(" ");
                }
            }

            System.out.println();
        }
    }
}
