# C-Programming-Lab-Programme-1
Added all C programming lab exercises with code and output
// 1. Add two numbers
#include <stdio.h>
int main() {
    int a, b, c;
    printf("Enter two numbers: ");
    scanf("%d %d", &a, &b);
    c = a + b;
    printf("%d + %d = %d\n", a, b, c);
    return 0;
}
// 2. Subtract two numbers
#include <stdio.h>
int main() {
    int a, b, c;
    printf("Enter two numbers: ");
    scanf("%d %d", &a, &b);
    c = a - b;
    printf("%d - %d = %d\n", a, b, c);
    return 0;
}
// 3. Multiply two numbers
#include <stdio.h>
int main() {
    int a, b, c;
    printf("Enter two numbers: ");
    scanf("%d %d", &a, &b);
    c = a * b;
    printf("%d * %d = %d\n", a, b, c);
    return 0;
}
// 4. Divide two numbers
#include <stdio.h>
int main() {
    float a, b, c;
    printf("Enter two numbers: ");
    scanf("%f %f", &a, &b);
    c = a / b;
    printf("%.2f / %.2f = %.2f\n", a, b, c);
    return 0;
}
// 5. Add, subtract, multiply, divide two numbers
#include <stdio.h>
int main() {
    float a, b;
    printf("Enter two numbers: ");
    scanf("%f %f", &a, &b);
    printf("Addition: %.2f\n", a + b);
    printf("Subtraction: %.2f\n", a - b);
    printf("Multiplication: %.2f\n", a * b);
    printf("Division: %.2f\n", a / b);
    return 0;
}
// 6. Convert hours into minutes
#include <stdio.h>
int main() {
    int hours;
    printf("Enter hours: ");
    scanf("%d", &hours);
    printf("%d hours = %d minutes\n", hours, hours * 60);
    return 0;
}
// 7. Convert minutes into hours
#include <stdio.h>
int main() {
    int minutes;
    printf("Enter minutes: ");
    scanf("%d", &minutes);
    printf("%d minutes = %d hours\n", minutes, minutes / 60);
    return 0;
}
// 8. Convert dollars into Rs (1$ = 48 Rs)
#include <stdio.h>
int main() {
    float dollars;
    printf("Enter dollars: ");
    scanf("%f", &dollars);
    printf("%.2f dollars = %.2f Rs\n", dollars, dollars * 48);
    return 0;
}
// 9. Convert Rs into dollars (1$ = 48 Rs)
#include <stdio.h>
int main() {
    float rs;
    printf("Enter Rs: ");
    scanf("%f", &rs);
    printf("%.2f Rs = %.2f dollars\n", rs, rs / 48);
    return 0;
}
// 10. Convert dollars into pounds (1$ = 48 Rs, 1 pound = 70 Rs)
#include <stdio.h>
int main() {
    float dollars, rs, pounds;
    printf("Enter dollars: ");
    scanf("%f", &dollars);
    rs = dollars * 48;
    pounds = rs / 70;
    printf("%.2f dollars = %.2f pounds\n", dollars, pounds);
    return 0;
}
// 11. Convert grams into kg
#include <stdio.h>
int main() {
    float grams;
    printf("Enter grams: ");
    scanf("%f", &grams);
    printf("%.2f grams = %.2f kg\n", grams, grams / 1000);
    return 0;
}
// 12. Convert kg into grams
#include <stdio.h>
int main() {
    float kg;
    printf("Enter kg: ");
    scanf("%f", &kg);
    printf("%.2f kg = %.2f grams\n", kg, kg * 1000);
    return 0;
}
// 13. Convert bytes into KB, MB, GB
#include <stdio.h>
int main() {
    long bytes;
    printf("Enter bytes: ");
    scanf("%ld", &bytes);
    printf("KB: %.2f\n", bytes / 1024.0);
    printf("MB: %.2f\n", bytes / (1024.0 * 1024));
    printf("GB: %.2f\n", bytes / (1024.0 * 1024 * 1024));
    return 0;
}
// 14. Celsius to Fahrenheit
#include <stdio.h>
int main() {
    float c;
    printf("Enter Celsius: ");
    scanf("%f", &c);
    printf("%.2f Celsius = %.2f Fahrenheit\n", c, (9.0/5)*c + 32);
    return 0;
}
// 15. Fahrenheit to Celsius
#include <stdio.h>
int main() {
    float f;
    printf("Enter Fahrenheit: ");
    scanf("%f", &f);
    printf("%.2f Fahrenheit = %.2f Celsius\n", f, (5.0/9)*(f - 32));
    return 0;
}
// 16. Interest calculation (I = PRN/100)
#include <stdio.h>
int main() {
    float P, R, N;
    printf("Enter Principal, Rate, and Time: ");
    scanf("%f %f %f", &P, &R, &N);
    printf("Interest = %.2f\n", (P * R * N) / 100);
    return 0;
}
// 17. Square area and perimeter
#include <stdio.h>
int main() {
    float L;
    printf("Enter side length: ");
    scanf("%f", &L);
    printf("Area = %.2f\n", L * L);
    printf("Perimeter = %.2f\n", 4 * L);
    return 0;
}
// 18. Rectangle area and perimeter
#include <stdio.h>
int main() {
    float L, B;
    printf("Enter length and breadth: ");
    scanf("%f %f", &L, &B);
    printf("Area = %.2f\n", L * B);
    printf("Perimeter = %.2f\n", 2 * (L + B));
    return 0;
}
// 19. Circle area
#include <stdio.h>
int main() {
    float R;
    printf("Enter radius: ");
    scanf("%f", &R);
    printf("Area = %.2f\n", (22.0/7) * R * R);
    return 0;
}
// 20. Triangle area
#include <stdio.h>
int main() {
    float H, L;
    printf("Enter height and base: ");
    scanf("%f %f", &H, &L);
    printf("Area = %.2f\n", (H * L) / 2);
    return 0;
}
// 21. Net salary calculation
#include <stdio.h>
int main() {
    float gross, allowance, deduction, net;
    printf("Enter gross salary: ");
    scanf("%f", &gross);
    allowance = gross * 0.10;
    deduction = gross * 0.03;
    net = gross + allowance - deduction;
    printf("Net Salary = %.2f\n", net);
    return 0;
}
// 22. Net sales calculation
#include <stdio.h>
int main() {
    float gross, discount, net;
    printf("Enter gross sales: ");
    scanf("%f", &gross);
    discount = gross * 0.10;
    net = gross - discount;
    printf("Net Sales = %.2f\n", net);
    return 0;
}
