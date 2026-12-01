# Students-Mark-Calculator-
# 1. Accept marks for three subjects from the user
math_marks = float(input("Enter Mathematics marks: "))
python_marks = float(input("Enter Python marks: "))
chemistry_marks = float(input("Enter Chemistry marks: "))

# 2. Calculate total marks and 3. average marks
total_marks = math_marks + python_marks + chemistry_marks
average_marks = total_marks / 3

# 4. Assign grade based on average
if average_marks >= 80:
    grade = "Grade A"
elif average_marks >= 60:
    grade = "Grade B"
else:
    grade = "Grade C"

# 5. Display total, average, and grade
print(f"\nTotal Marks: {total_marks}")
print(f"Average Marks: {average_marks:.2f}")
print(f"Grade: {grade}")
