An array A consisting of N integers is given. Rotation of the array means that each element is shifted right by one index, and the last element of the array is moved to the first place. For example, the rotation of array A = [3, 8, 9, 7, 6] is [6, 3, 8, 9, 7] (elements are shifted right by one index and 6 is moved to the first place).

The goal is to rotate array A K times; that is, each element of A will be shifted to the right K times.

Write a function:

class Solution { public int[] solution(int[] A, int K); }

that, given an array A consisting of N integers and an integer K, returns the array A rotated K times.

For example, given

    A = [3, 8, 9, 7, 6]
    K = 3
the function should return [9, 7, 6, 3, 8]. Three rotations were made:

    [3, 8, 9, 7, 6] -> [6, 3, 8, 9, 7]
    [6, 3, 8, 9, 7] -> [7, 6, 3, 8, 9]
    [7, 6, 3, 8, 9] -> [9, 7, 6, 3, 8]
For another example, given

    A = [0, 0, 0]
    K = 1
the function should return [0, 0, 0]

Given

    A = [1, 2, 3, 4]
    K = 4
the function should return [1, 2, 3, 4]

Assume that:

N and K are integers within the range [0..100];
each element of array A is an integer within the range [−1,000..1,000].
In your solution, focus on correctness. The performance of your solution will not be the focus of the assessment.




using System;


class Solution {
    public int[] solution(int[] A, int K) {

        if (A.Length == 0 || A == null) return A;

        int p = K % A.Length;

        if ( p == A.Length || p == 0) return A;

        int[] B = new int [A.Length];

        int t = A.Length - p;

        for(int i = t, r= 0; r < A.Length; i++, r++)
        {
            if (i >= A.Length)
                i %= A.Length;
            
            B[r] = A[i];
        }
        return B;
    }
}


Analysis
[expand all](https://app.codility.com/demo/results/trainingZCXW2J-KSE/#)Example tests
[▶](https://app.codility.com/demo/results/trainingZCXW2J-KSE/#)example
first example test✔OK
[▶](https://app.codility.com/demo/results/trainingZCXW2J-KSE/#)example2
second example test✔OK
[▶](https://app.codility.com/demo/results/trainingZCXW2J-KSE/#)example3
third example test✔OK
[expand all](https://app.codility.com/demo/results/trainingZCXW2J-KSE/#)Correctness tests
[▶](https://app.codility.com/demo/results/trainingZCXW2J-KSE/#)extreme_empty
empty array✔OK
[▶](https://app.codility.com/demo/results/trainingZCXW2J-KSE/#)single
one element, 0 <= K <= 5✔OK
[▶](https://app.codility.com/demo/results/trainingZCXW2J-KSE/#)double
two elements, K <= N✔OK
[▶](https://app.codility.com/demo/results/trainingZCXW2J-KSE/#)small1
small functional tests, K < N✔OK
[▶](https://app.codility.com/demo/results/trainingZCXW2J-KSE/#)small2
small functional tests, K >= N✔OK
[▶](https://app.codility.com/demo/results/trainingZCXW2J-KSE/#)small_random_all_rotations
small random sequence, all rotations, N = 15✔OK
[▶](https://app.codility.com/demo/results/trainingZCXW2J-KSE/#)medium_random
medium random sequence, N = 100✔OK
[▶](https://app.codility.com/demo/results/trainingZCXW2J-KSE/#)maximal
maximal N and K✔OK