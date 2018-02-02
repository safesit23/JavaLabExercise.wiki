Write method "public static int examChecking(char[]stdAnswer,char[] solAnswer)"
for checking answers from student.

If it correct get 2 point/answer but if it wrong -1 point/answer.

**LEVEL 1:**

If student answers not equals solutions, returns -10.

Example 

stdAnswer : {'A', 'B', 'C'};

solAnswer : {'B', 'C', 'D', 'A', 'B'};

Point = `-10`;


**LEVEL 2:**

If student answers not equals solutions, you need to check only student Answer.

Example 

stdAnswer : {'A', 'B', 'C'};

solAnswer : {'B', 'B', 'C', 'A', 'B'};

Point = `3`;

**LEVEL 3:**

If student answers not equals solutions, you need to check student Answer and 
-1/question that student not answer.

Example 

stdAnswer : {'A', 'B', 'C'};

solAnswer : {'B', 'B', 'C', 'A', 'B'};

Point = `1`;