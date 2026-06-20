# CodeAlpha_Studentgradetracker
import java.util.ArrayList;
import java.util.Scanner;

public class StudentGradeTracker {

    static class Student {
        String name;
        ArrayList<Double> grades;

        Student(String name) {
            this.name = name;
            this.grades = new ArrayList<>();
        }

        void addGrade(double grade) {
            grades.add(grade);
        }

        double getAverage() {
            if (grades.isEmpty()) return 0;
            double sum = 0;
            for (double g : grades) sum += g;
            return sum / grades.size();
        }

        double getHighest() {
            if (grades.isEmpty()) return 0;
            double max = grades.get(0);
            for (double g : grades) if (g > max) max = g;
            return max;
        }

        double getLowest() {
            if (grades.isEmpty()) return 0;
            double min = grades.get(0);
            for (double g : grades) if (g < min) min = g;
            return min;
        }

        String getLetterGrade() {
            double avg = getAverage();
            if (avg >= 90) return "A";
            else if (avg >= 80) return "B";
            else if (avg >= 70) return "C";
            else if (avg >= 60) return "D";
            else return "F";
        }
    }

    static ArrayList<Student> students = new ArrayList<>();
    static Scanner scanner = new Scanner(System.in);

    public static void main(String[] args) {
        System.out.println("========================================");
        System.out.println("       STUDENT GRADE TRACKER            ");
        System.out.println("========================================");

        boolean running = true;
        while (running) {
            System.out.println("\n--- MENU ---");
            System.out.println("1. Add Student");
            System.out.println("2. Add Grade to Student");
            System.out.println("3. View Student Report");
            System.out.println("4. View All Students Summary");
            System.out.println("5. Exit");
            System.out.print("Choose option: ");

            int choice = getIntInput();
            switch (choice) {
                case 1: addStudent(); break;
                case 2: addGrade(); break;
                case 3: viewStudentReport(); break;
                case 4: viewAllStudents(); break;
                case 5: running = false; System.out.println("Goodbye!"); break;
                default: System.out.println("Invalid option. Try again.");
            }
        }
    }

    static void addStudent() {
        System.out.print("Enter student name: ");
        String name = scanner.nextLine().trim();
        if (name.isEmpty()) { System.out.println("Name cannot be empty."); return; }
        for (Student s : students) {
            if (s.name.equalsIgnoreCase(name)) {
                System.out.println("Student already exists.");
                return;
            }
        }
        students.add(new Student(name));
        System.out.println("Student '" + name + "' added successfully.");
    }

    static void addGrade() {
        if (students.isEmpty()) { System.out.println("No students found. Add a student first."); return; }
        System.out.print("Enter student name: ");
        String name = scanner.nextLine().trim();
        Student student = findStudent(name);
        if (student == null) { System.out.println("Student not found."); return; }

        System.out.print("Enter grade (0-100): ");
        double grade = getDoubleInput();
        if (grade < 0 || grade > 100) { System.out.println("Grade must be between 0 and 100."); return; }
        student.addGrade(grade);
        System.out.println("Grade " + grade + " added for " + student.name);
    }

    static void viewStudentReport() {
        if (students.isEmpty()) { System.out.println("No students found."); return; }
        System.out.print("Enter student name: ");
        String name = scanner.nextLine().trim();
        Student student = findStudent(name);
        if (student == null) { System.out.println("Student not found."); return; }

        System.out.println("\n--- Report for " + student.name + " ---");
        if (student.grades.isEmpty()) {
            System.out.println("No grades recorded yet.");
            return;
        }
        System.out.println("Grades     : " + student.grades);
        System.out.printf("Average    : %.2f%n", student.getAverage());
        System.out.printf("Highest    : %.2f%n", student.getHighest());
        System.out.printf("Lowest     : %.2f%n", student.getLowest());
        System.out.println("Letter     : " + student.getLetterGrade());
    }

    static void viewAllStudents() {
        if (students.isEmpty()) { System.out.println("No students found."); return; }
        System.out.println("\n========================================");
        System.out.printf("%-20s %-10s %-10s %-10s %-6s%n", "Name", "Average", "Highest", "Lowest", "Grade");
        System.out.println("----------------------------------------");
        for (Student s : students) {
            if (s.grades.isEmpty()) {
                System.out.printf("%-20s %-10s %-10s %-10s %-6s%n", s.name, "N/A", "N/A", "N/A", "N/A");
            } else {
                System.out.printf("%-20s %-10.2f %-10.2f %-10.2f %-6s%n",
                    s.name, s.getAverage(), s.getHighest(), s.getLowest(), s.getLetterGrade());
            }
        }
        System.out.println("========================================");
        System.out.println("Total Students: " + students.size());
    }

    static Student findStudent(String name) {
        for (Student s : students) {
            if (s.name.equalsIgnoreCase(name)) return s;
        }
        return null;
    }

    static int getIntInput() {
        try {
            int val = Integer.parseInt(scanner.nextLine().trim());
            return val;
        } catch (NumberFormatException e) {
            return -1;
        }
    }

    static double getDoubleInput() {
        try {
            return Double.parseDouble(scanner.nextLine().trim());
        } catch (NumberFormatException e) {
            return -1;
        }
    }
}