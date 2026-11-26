# Scholarship
University Scholarship Allocation System
1. Problem Statement
Develop a Python program to evaluate university scholarship applicants using
aggregate marks, subject-wise minimum marks, attendance percentage, and annual
family income. The system identifies eligible applicants, ranks them using
predefined rules, resolves ties, and allocates the available scholarships.
2. Objectives
- Accept applicant details through keyboard input.
- Calculate aggregate percentage from subject marks.
- Check all scholarship eligibility conditions.
- Separate eligible and rejected applicants.
- Rank eligible applicants according to merit.
- Resolve ties using clear, predefined rules.
- Allocate scholarships and display a waitlist.
3. Assumptions
The problem statement does not provide exact cut-off values or tie-breaking
rules. The following sample policy is used in this program. Replace these
values with official university rules if they are provided.
Criterion	Assumed rule
Number of subjects	5
Marks per subject	Out of 100
Aggregate percentage	At least 75%
Minimum mark in every subject	At least 60/100
Attendance	At least 75%
Annual family income	At most Rs. 2,50,000


Additional assumptions:
- Aggregate percentage is the average of the five subject marks.
- An applicant must satisfy every eligibility condition.
- The number of scholarship seats is entered by the user.
- Application IDs are unique.
- Applicants who qualify but are not within the available seats are waitlisted.
4. Algorithm
1. Start the program.
2. Read the number of applicants and available scholarship seats.
3. For every applicant:
   - Read application ID and student name.
   - Read marks in five subjects.
   - Read attendance percentage and annual family income.
   - Calculate aggregate percentage.
4. Check whether aggregate marks are at least 75%.
5. Check whether every subject mark is at least 60.
6. Check whether attendance is at least 75%.
7. Check whether annual family income is not more than Rs. 2,50,000.
8. If all conditions are satisfied, add the applicant to the eligible list.
   Otherwise, add the applicant and rejection reason to the rejected list.
9. Sort eligible applicants using the ranking and tie-breaking rules.
10. Select the top applicants up to the number of scholarship seats.
11. Display the merit list, selected list, waitlist, and rejected list.
12. Stop.
5. Flowchart
             +-------------+
             |    START    |
             +------+------+
                    |
       +------------v-------------+
       | Read applicant count and |
       | scholarship seat count  |
       +------------+-------------+
                    |
       +------------v-------------+
       | Read applicant details   |
       | and calculate aggregate |
       +------------+-------------+
                    |
       +------------v-------------+
       | Check aggregate, subject |
       | marks, attendance, income|
       +------------+-------------+
                    |
             +------v------+
             | All criteria|
             |   passed?   |
             +--+--------+--+
              Yes        No
               |          |
      +--------v----+  +--v-----------+
      | Add to      |  | Store in     |
      | eligible    |  | rejected list|
      +--------+----+  +------+-------+
               |              |
               +------+-------+
                      |
             +--------v---------+
             | More applicants? |
             +----+---------+---+
                  | Yes     | No
                  +--repeat-+
                            |
                  +---------v---------+
                  | Sort eligible list|
                  | using tie-breaks  |
                  +---------+---------+
                            |
                  +---------v---------+
                  | Allocate seats    |
                  +---------+---------+
                            |
                  +---------v---------+
                  | Display all lists |
                  +---------+---------+
                            |
                       +----v----+
                       |   STOP  |
                       +---------+
6. Pseudocode
START
INPUT applicant_count
INPUT scholarship_seats

eligible = empty list
rejected = empty list

FOR each applicant
    INPUT application_id and name
    INPUT five subject marks
    INPUT attendance
    INPUT annual family income

    aggregate = sum(subject marks) / 5

    IF aggregate >= 75 AND every subject mark >= 60
       AND attendance >= 75 AND income <= 250000 THEN
        ADD applicant to eligible
    ELSE
        ADD applicant and reason to rejected
    END IF
END FOR

SORT eligible BY:
    aggregate descending
    attendance descending
    income ascending
    application_id alphabetical ascending

selected = first scholarship_seats applicants
waitlisted = remaining eligible applicants

DISPLAY eligible merit list
DISPLAY selected applicants
DISPLAY waitlisted applicants
DISPLAY rejected applicants and reasons
STOP
7. Tie-Breaking Rules
Eligible students are ranked using the following priority:
1. Aggregate marks: Higher aggregate percentage receives the better rank.
2. Attendance: If aggregate marks are equal, higher attendance receives
   the better rank.
3. Family income: If aggregate and attendance are equal, lower annual
   family income receives the better rank.
4. Application ID: If all previous values are equal, the alphabetically
   earlier application ID receives the better rank.
8. Python Source Code
The complete program is available in main.py.

Python concepts used:
- Variables and constants
- input() and print()
- Numeric type conversion
- Conditional statements (if, elif, else)
- Loops (for, while)
- Lists and dictionaries
- Functions and return values
- sum(), min(), and sort()
- Exception handling with try and except
No external Python libraries are required.
9. Test Cases
Test	Subject marks	Attendance	Income (Rs.)	Expected result
TC1	80, 78, 85, 76, 81	90	200000	Eligible
TC2	80, 80, 80, 80, 80	74	200000	Rejected: attendance
TC3	80, 80, 80, 80, 55	90	200000	Rejected: subject mark
TC4	80, 80, 80, 80, 80	90	260000	Rejected: income
TC5	70, 70, 70, 70, 70	90	200000	Rejected: aggregate
TC6	75, 75, 75, 75, 75	75	250000	Eligible (boundary values)


Tie-breaking test
Assume two eligible students have the same aggregate percentage of 80%.
Applicant	Attendance	Income (Rs.)
Student A	85%	2,00,000
Student B	90%	2,20,000


Student B ranks higher because attendance is considered before income.
If attendance is also equal, the student with lower income ranks higher.
If income is also equal, application ID decides the order alphabetically.
10. Sample Output Format
The program displays:
- Eligible applicants in merit order.
- Selected scholarship recipients.
- Waitlisted eligible applicants.
- Rejected applicants with reasons.
Run the program with test data to generate the actual console output for
your submission's output screenshot.
11. Conclusion
The University Scholarship Allocation System automates the process of
checking scholarship eligibility and preparing a merit list. It applies
aggregate marks, subject-wise minimum marks, attendance, and family income
criteria consistently. It also resolves ties using transparent rules and
allocates scholarships according to the available seats. The sample cut-offs
and tie-breaking policy should be updated to match the university's official
scholarship regulations.
