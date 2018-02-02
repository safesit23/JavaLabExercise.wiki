Write method "public static int examChecking(char[]stdAnswer,char[] solAnswer)"
for checking answers from student.

If it correct get 2 point/answer but if it wrong -1 point/answer.

**LEVEL 1:**

If student answers not equals solutions, returns null.

Example 

stdAnswer : {'A', 'B', 'C'};

solAnswer = new char[] {'B', 'C', 'D', 'A', 'B'};

Point = `-10`;


**LEVEL 2:**

If student answers not equals solutions, you need to check only student Answer.

Example 

stdAnswer : {'A', 'B', 'C'};

solAnswer = new char[] {'B', 'B', 'C', 'A', 'B'};

Point = `3`;