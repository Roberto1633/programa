
package com.mycompany.romachaca;
import java.util.Scanner;
public class Romachaca {

    // Pasos 3, 4 y 5: Yi = a*Xi ; X(i+1) = D dígitos del centro ; r(i+1) = 0.D dígitos del centro
    static void generar(int i, int n, long xi, long a, int D, double[] r) {
        if (i == n) return;                           // paso 5: ya se generaron los n números

        long yi = a * xi;                             // Yi = a * Xi
        String s = String.valueOf(yi);
        while (s.length() < 2 * D) s = "0" + s;       // completar a 2D dígitos con ceros

        int inicio = (s.length() - D) / 2;            // D dígitos del centro
        long xSig = Long.parseLong(s.substring(inicio, inicio + D));
        r[i] = xSig / Math.pow(10, D);                // r(i+1) = 0.D dígitos del centro

        System.out.printf("%3d | %-12d | %-20d | %-12d | %." + D + "f%n",
                          i, xi, yi, xSig, r[i]);

        generar(i + 1, n, xSig, a, D, r);            // se repite el paso 4 (recursividad)
    }

    // Suma recursiva de los ri
    static double suma(double[] r, int i) {
        if (i == r.length) return 0;
        return r[i] + suma(r, i + 1);
    }

    // Z(alfa/2) según alfa
    static double obtenerZ(double alfa, Scanner sc) {
        if (alfa == 0.01) return 2.576;
        if (alfa == 0.02) return 2.326;
        if (alfa == 0.05) return 1.96;
        if (alfa == 0.10) return 1.645;
        System.out.print("Ingresa Z(alfa/2) manualmente: ");
        return sc.nextDouble();
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        // Paso 1: semilla X0 con D dígitos (D > 3)
        System.out.print("Semilla (X0) con D digitos mayor a 3: ");
        long x0 = sc.nextLong();
        int D = String.valueOf(x0).length();

        if (D <= 3 || D > 9) {
            System.out.println("Error: D debe ser mayor a 3 (y máximo 9).");
            return;
        }

        // Paso 2: constante a con D dígitos
        System.out.print("Constante (a) con " + D + " digitos: ");
        long a = sc.nextLong();
        if (String.valueOf(a).length() != D) {
            System.out.println("Error: la constante debe tener " + D + " digitos, igual que la semilla.");
            return;
        }

        System.out.print("Cantidad de numeros a generar (n): ");
        int n = sc.nextInt();

        System.out.print("Nivel de error(alfa, ej. 0.05): ");
        double alfa = sc.nextDouble();
        double z = obtenerZ(alfa, sc);

        double[] r = new double[n];

        System.out.println("\n  i | Xi           | Yi = a*Xi            | X(i+1)       | r(i+1)");
        generar(0, n, x0, a, D, r);

        // ----- PRUEBA DE MEDIAS -----
        double promedio = suma(r, 0) / n;
        double li = 0.5 - z * (1.0 / Math.sqrt(12.0 * n));
        double ls = 0.5 + z * (1.0 / Math.sqrt(12.0 * n));

        System.out.println("\n===== PRUEBA DE MEDIAS =====");
        System.out.printf("alfa = %.2f  |  Z(alfa/2) = %.3f%n", alfa, z);
        System.out.printf("Promedio de los ri: %.5f%n", promedio);
        System.out.printf("Limite inferior (LI): %.5f%n", li);
        System.out.printf("Limite superior (LS): %.5f%n", ls);

        if (promedio >= li && promedio <= ls) {
            System.out.println("NO se rechaza H0: los números pasan la prueba de medias.");
        } else {
            System.out.println("SE RECHAZA H0: los numeros NO pasan la prueba de medias.");
        }
        sc.close();
    }
}
