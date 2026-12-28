# report_card.py - Class Report Card

def is_valid_name(text):
    """Check if the student name is valid."""
    text = text.strip()

    if text != "" and text.replace(" ", "").isalpha():
        return True

    return False


def read_score(prompt):
    """Read and validate a score between 0 and 20."""
    while True:
        text = input(prompt).strip()

        if text.isdecimal():
            score = int(text)

            if score >= 0 and score <= 20:
                return score

        print("Please enter a number between 0 and 20.")


def grade(average):
    """Return the letter grade based on the average."""
    if average >= 17:
        return "A"
    elif average >= 14:
        return "B"
    elif average >= 10:
        return "C"
    else:
        return "F"


def print_report(report):
    """Print the class report."""
    print()
    print("=" * 40)
    print("CLASS REPORT CARD".center(40))
    print("=" * 40)

    print(f"{'Name':<16} {'Average':>8} {'Grade':>6}")
    print("-" * 40)

    print(report, end="")

    print("=" * 40)


def main():
    student_count = 0
    total_score = 0
    passed_count = 0

    a_count = 0
    b_count = 0
    c_count = 0
    f_count = 0

    best_avg = -1
    best_name = ""

    report = ""

    while True:
        name = input("Student name: ").strip()

        if name.lower() == "end":
            break

        if not is_valid_name(name):
            print("Invalid name. Use letters and spaces only.")
            continue

        name = name.title()

        s1 = read_score("Score 1 (0-20): ")
        s2 = read_score("Score 2 (0-20): ")
        s3 = read_score("Score 3 (0-20): ")

        average = round((s1 + s2 + s3) / 3, 2)

        letter = grade(average)

        report += f"{name[:16]:<16} {average:>8.2f} {letter:>6}\n"

        student_count += 1
        total_score += s1 + s2 + s3

        if average >= 10:
            passed_count += 1

        if letter == "A":
            a_count += 1
        elif letter == "B":
            b_count += 1
        elif letter == "C":
            c_count += 1
        else:
            f_count += 1

        if average > best_avg:
            best_avg = average
            best_name = name

    if student_count == 0:
        print("No students were recorded.")
    else:
        print_report(report)

        class_average = total_score / (student_count * 3)

        print()
        print("CLASS STATISTICS")
        print("-" * 40)

        print(f"Number of students: {student_count}")
        print(f"Class average: {class_average:.2f}")
        print(f"Best student: {best_name} ({best_avg:.2f})")
        print(f"Passed students: {passed_count}")

        print(f"A grades: {a_count}")
        print(f"B grades: {b_count}")
        print(f"C grades: {c_count}")
        print(f"F grades: {f_count}")

        print("=" * 40)


if __name__ == "__main__":
    main()
