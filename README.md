# Ex.No.6 – AI-Assisted Programming and Debugging

**Date:** 06-12-2026  
**Register No.:**212225040299
**Name:**PIRUTHIVIRAJ G

## 1. Aim

To use multiple AI tools to generate Python, C, and Java programs for a common application, identify and fix bugs, optimize the code, analyse time and space complexity, generate unit tests, and compare manual coding with AI-assisted coding.

## 2. AI Tools Required

- ChatGPT
- Google Gemini
- Microsoft Copilot

## 3. Application Selected

### Student Performance Analyzer

The application accepts marks for multiple subjects, calculates the total and average, assigns a grade, and displays whether the student has passed or failed.

### Requirements

1. Read the number of subjects.
2. Accept marks from 0 to 100 for each subject.
3. Calculate the total and average.
4. Assign grades:
   - A: Average >= 90
   - B: Average >= 80
   - C: Average >= 70
   - D: Average >= 60
   - E: Average >= 50
   - F: Average < 50
5. A student passes only if every subject mark is at least 40.
6. Reject invalid input.

## 4. Persona-Based Prompt

**Persona:** Act as an experienced software programmer and debugging expert.

### Prompt

```text
Act as an experienced programmer. Develop a Student Performance
Analyzer in Python, C, and Java. The program must accept the number of
subjects and their marks, validate that the number of subjects is
positive and every mark is between 0 and 100, calculate the total and
average, assign a grade using the specified grading scale, and
determine pass or fail (a student passes only when every subject mark
is at least 40). Provide clean, beginner-friendly code. Explain
possible bugs, suggest optimizations, analyse time and space
complexity, and generate test cases for normal, boundary, and invalid
inputs.
```

## 5. Python Program

```python
def analyze_marks(marks):
    if not marks:
        raise ValueError("At least one subject is required")

    if any(mark < 0 or mark > 100 for mark in marks):
        raise ValueError("Marks must be between 0 and 100")

    total = sum(marks)
    average = total / len(marks)

    if average >= 90:
        grade = "A"
    elif average >= 80:
        grade = "B"
    elif average >= 70:
        grade = "C"
    elif average >= 60:
        grade = "D"
    elif average >= 50:
        grade = "E"
    else:
        grade = "F"

    result = "Pass" if all(mark >= 40 for mark in marks) else "Fail"
    return total, average, grade, result


try:
    n = int(input("Enter number of subjects: "))

    if n <= 0:
        raise ValueError("Number of subjects must be positive")

    marks = []

    for i in range(n):
        mark = float(input(f"Enter mark {i + 1}: "))
        marks.append(mark)

    total, average, grade, result = analyze_marks(marks)

    print("Total:", total)
    print("Average:", round(average, 2))
    print("Grade:", grade)
    print("Result:", result)

except ValueError as error:
    print("Invalid input:", error)
```

## 6. C Program

```c
#include <stdio.h>

int main(void) {
    int n, i, pass = 1;
    float mark, total = 0.0f, average;
    char grade;

    printf("Enter number of subjects: ");

    if (scanf("%d", &n) != 1 || n <= 0) {
        printf("Invalid number of subjects.\n");
        return 1;
    }

    for (i = 0; i < n; i++) {
        printf("Enter mark %d: ", i + 1);

        if (scanf("%f", &mark) != 1 || mark < 0 || mark > 100) {
            printf("Invalid mark. Enter a value from 0 to 100.\n");
            return 1;
        }

        total += mark;

        if (mark < 40) {
            pass = 0;
        }
    }

    average = total / n;

    if (average >= 90) grade = 'A';
    else if (average >= 80) grade = 'B';
    else if (average >= 70) grade = 'C';
    else if (average >= 60) grade = 'D';
    else if (average >= 50) grade = 'E';
    else grade = 'F';

    printf("Total: %.2f\n", total);
    printf("Average: %.2f\n", average);
    printf("Grade: %c\n", grade);
    printf("Result: %s\n", pass ? "Pass" : "Fail");

    return 0;
}
```

## 7. Java Program

```java
import java.util.Scanner;

public class StudentPerformanceAnalyzer {

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter number of subjects: ");

        if (!sc.hasNextInt()) {
            System.out.println("Invalid number of subjects.");
            sc.close();
            return;
        }

        int n = sc.nextInt();

        if (n <= 0) {
            System.out.println("Number of subjects must be positive.");
            sc.close();
            return;
        }

        double total = 0;
        boolean pass = true;

        for (int i = 1; i <= n; i++) {
            System.out.print("Enter mark " + i + ": ");

            if (!sc.hasNextDouble()) {
                System.out.println("Invalid mark.");
                sc.close();
                return;
            }

            double mark = sc.nextDouble();

            if (mark < 0 || mark > 100) {
                System.out.println("Mark must be between 0 and 100.");
                sc.close();
                return;
            }

            total += mark;

            if (mark < 40) {
                pass = false;
            }
        }

        double average = total / n;
        char grade;

        if (average >= 90) grade = 'A';
        else if (average >= 80) grade = 'B';
        else if (average >= 70) grade = 'C';
        else if (average >= 60) grade = 'D';
        else if (average >= 50) grade = 'E';
        else grade = 'F';

        System.out.printf("Total: %.2f%n", total);
        System.out.printf("Average: %.2f%n", average);
        System.out.println("Grade: " + grade);
        System.out.println("Result: " + (pass ? "Pass" : "Fail"));

        sc.close();
    }
}
```

## 8. Sample Input and Output

### Input

```text
Enter number of subjects: 5
Enter mark 1: 95
Enter mark 2: 88
Enter mark 3: 92
Enter mark 4: 85
Enter mark 5: 90
```

### Output

```text
Total: 450.0
Average: 90.0
Grade: A
Result: Pass
```

## 9. Bug Identification and Debugging

| Possible Bug | Why It Occurs | Correction |
|---|---|---|
| Division by zero | Number of subjects is zero | Check that the subject count is positive |
| Invalid average | Marks are outside the valid range | Validate every mark between 0 and 100 |
| Incorrect pass result | Only the average is checked | Check every subject mark against 40 |
| Wrong grade | Grade conditions are checked in the wrong order | Check thresholds from highest to lowest |
| Input crash | User enters text instead of a number | Validate input before processing |

## 10. Code Optimization

- Calculate the total and pass status in a single loop.
- Avoid repeating the same calculations.
- Validate input before using it.
- Use meaningful variable names.
- In C and Java, calculate the total and pass status as marks are entered, so there is no need to store all marks.
- In Python, built-in functions such as `sum()` and `all()` make the logic clear.

## 11. Time and Space Complexity

Let **n** represent the number of subjects.

| Operation | Time Complexity |
|---|---|
| Reading and validating marks | O(n) |
| Calculating total and pass status | O(n) |
| Calculating average and grade | O(1) |
| Overall time complexity | O(n) |

**Space Complexity:**

- Python implementation: O(n) because the marks are stored in a list.
- C and Java implementations: O(1) auxiliary space because marks are processed one at a time without storing an array.

## 12. Unit Test Cases

| Test Case | Marks | Expected Result |
|---|---|---|
| All high marks | 95, 88, 92 | Average 91.67, Grade A, Pass |
| Grade B boundary | 80, 80 | Average 80, Grade B, Pass |
| Minimum passing marks | 40, 40, 40 | Average 40, Grade F, Pass |
| One subject below 40 | 90, 35, 85 | Grade based on average, Fail |
| Zero mark | 0, 80 | Average 40, Grade F, Fail |
| Mark above 100 | 75, 110 | Invalid input |
| Negative mark | 70, -5 | Invalid input |
| No subjects | Empty input / 0 subjects | Invalid input |

### Python Unit Tests

Save the Python implementation in `student_analyzer.py`.

Save the following test code in `test_student_analyzer.py`.

```python
import unittest
from student_analyzer import analyze_marks


class TestStudentAnalyzer(unittest.TestCase):

    def test_grade_a_and_pass(self):
        self.assertEqual(
            analyze_marks([95, 88, 92]),
            (275, 91.66666666666667, "A", "Pass")
        )

    def test_minimum_marks_pass(self):
        self.assertEqual(
            analyze_marks([40, 40, 40]),
            (120, 40.0, "F", "Pass")
        )

    def test_one_subject_below_40(self):
        self.assertEqual(analyze_marks([90, 35, 85])[3], "Fail")

    def test_invalid_mark(self):
        with self.assertRaises(ValueError):
            analyze_marks([70, 110])

    def test_empty_marks(self):
        with self.assertRaises(ValueError):
            analyze_marks([])


if __name__ == "__main__":
    unittest.main()
```

### Run the Tests

```bash
python -m unittest test_student_analyzer.py
```

## 13. Manual Coding vs AI-Assisted Coding

| Criteria | Manual Coding | AI-Assisted Coding |
|---|---|---|
| Code generation | Written line by line | Generated from prompts |
| Development time | Usually takes more time | Can reduce initial coding time |
| Debugging | Programmer identifies errors | AI can suggest possible errors and fixes |
| Code explanation | Requires personal analysis | AI can explain code step by step |
| Optimization | Depends on programmer knowledge | AI can suggest improvements |
| Accuracy | Depends on programmer experience | Must be verified and tested |
| Learning | Builds problem-solving skills | Supports learning when code is understood |

### Analysis

AI-assisted programming can speed up code generation and provide useful debugging suggestions. However, AI-generated code may contain logical errors or fail in boundary cases. Therefore, the programmer must review, run, test, and understand the code before using it.

## 14. Code Quality Analysis

| Quality Factor | Observation |
|---|---|
| Readability | Meaningful names and simple conditions improve readability |
| Correctness | Input validation and test cases help ensure correct results |
| Efficiency | A single pass through the marks gives O(n) time complexity |
| Maintainability | Grade thresholds can be modified easily |
| Reliability | Invalid inputs are handled before calculation |
| Portability | The same application logic is implemented in Python, C, and Java |

## 15. Conclusion

AI tools were used to generate and analyse a Student Performance Analyzer in Python, C, and Java. The generated programs were reviewed for bugs, optimized, and evaluated using time complexity, space complexity, and unit test cases. The comparison shows that AI-assisted coding can reduce development time and support debugging, while manual review and testing remain essential for producing reliable software.

## 16. Result

The Student Performance Analyzer was implemented in Python, C, and Java with the support of AI-assisted programming. The code was analysed, optimized, and tested successfully. Thus, the experiment demonstrates how AI tools can assist in programming and debugging.
