## Problem List

| No. | Problem |
| --- | ------- |
| 1 | [Count Frequency of Elements](#problem-1-count-frequency-of-elements) |
| 2 | [Find the First Repeating Element](#problem-2-find-the-first-repeating-element) |
| 3 | [Check if a Number is Prime](#problem-3-check-if-a-number-is-prime) |
| 4 | [Reverse a String](#problem-4-reverse-a-string) |
| 5 | [Calculate Factorial](#problem-5-calculate-factorial) |
| 6 | [Sum of Array Elements](#problem-6-sum-of-array-elements) |
| 7 | [Find the Maximum Element](#problem-7-find-the-maximum-element) |
| 8 | [Check Palindrome String](#problem-8-check-palindrome-string) |
| 9 | [Count Vowels in a String](#problem-9-count-vowels-in-a-string) |
| 10 | [Nth Fibonacci Number](#problem-10-nth-fibonacci-number) |
| 11 | [Even or Odd](#problem-11-even-or-odd) |
| 12 | [Sum of Digits](#problem-12-sum-of-digits) |
| 13 | [Reverse a Number](#problem-13-reverse-a-number) |
| 14 | [GCD of Two Numbers](#problem-14-gcd-of-two-numbers) |
| 15 | [LCM of Two Numbers](#problem-15-lcm-of-two-numbers) |
| 16 | [Count Even and Odd Numbers](#problem-16-count-even-and-odd-numbers) |
| 17 | [Second Largest Element](#problem-17-second-largest-element) |
| 18 | [Reverse an Array](#problem-18-reverse-an-array) |
| 19 | [Linear Search](#problem-19-linear-search) |
| 20 | [Power of Two](#problem-20-power-of-two) |
| 21 | [Sum of First N Natural Numbers](#problem-21-sum-of-first-n-natural-numbers) |
| 22 | [Count Primes up to N](#problem-22-count-primes-up-to-n) |
| 23 | [Check if Array is Sorted](#problem-23-check-if-array-is-sorted) |
| 24 | [Count Distinct Elements](#problem-24-count-distinct-elements) |
| 25 | [Convert to Uppercase](#problem-25-convert-to-uppercase) |
| 26 | [Count Occurrences of a Character](#problem-26-count-occurrences-of-a-character) |
| 27 | [Leap Year](#problem-27-leap-year) |
| 28 | [Multiplication Table](#problem-28-multiplication-table) |
| 29 | [Check Palindrome Number](#problem-29-check-palindrome-number) |
| 30 | [Pair With Given Sum](#problem-30-pair-with-given-sum) |
| 31 | [Find the Second Largest Number (Single Pass)](#problem-31-find-the-second-largest-number-single-pass) |
| 32 | [Find the Third Largest Number](#problem-32-find-the-third-largest-number) |
| 33 | [Shortest Path in a Grid (BFS)](#problem-33-shortest-path-in-a-grid-bfs) |
| 34 | [Count the Number of Islands (DFS)](#problem-34-count-the-number-of-islands-dfs) |
| 35 | [Minimum Coin Change (Dynamic Programming)](#problem-35-minimum-coin-change-dynamic-programming) |
| 36 | [Shortest Path in a Weighted Graph (Dijkstra)](#problem-36-shortest-path-in-a-weighted-graph-dijkstra) |
| 37 | [Elements With At Least Two Greater Elements](#problem-37-elements-with-at-least-two-greater-elements) |
| 38 | [Segregate Even and Odd Numbers](#problem-38-segregate-even-and-odd-numbers) |
| 39 | [Last Remaining Coin (Greedy Game)](#problem-39-last-remaining-coin-greedy-game) |
| 40 | [Maximum Product of Two Elements](#problem-40-maximum-product-of-two-elements) |
| 41 | [Good or Bad String (Wildcard '?')](#problem-41-good-or-bad-string-wildcard-) |
| 42 | [Sharing Funny Stories (Minimum Messages)](#problem-42-sharing-funny-stories-minimum-messages) |
| 43 | [Spider Climbing a Well](#problem-43-spider-climbing-a-well) |
| 44 | [Smallest Subarray With Sum Greater Than X](#problem-44-smallest-subarray-with-sum-greater-than-x) |
| 45 | [Smallest Substring Containing 0, 1 and 2](#problem-45-smallest-substring-containing-0-1-and-2) |
| 46 | [Inorder Traversal of a Binary Tree](#problem-46-inorder-traversal-of-a-binary-tree) |
| 47 | [Count Digits That Divide the Number](#problem-47-count-digits-that-divide-the-number) |
| 48 | [Subarray With Given Sum](#problem-48-subarray-with-given-sum) |
| 49 | [Subarray With Zero Sum](#problem-49-subarray-with-zero-sum) |

---

## Problem: 1 (Count Frequency of Elements)

**Description:** Given an array of N integers (where `1 <= N <= 10^5` and values are in range `1 <= A[i] <= 10^5`), count how many times each number appears and print the frequency for all unique elements in increasing order.

**Sample Input:**

```
7
3 1 2 2 4 3 1
```

**Sample Output:**

```
1: 2
2: 2
3: 2
4: 1
```

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {

    int N;
    cin >> N;
    vector<int> A(N);

    for (int i = 0; i < N; ++i)
        cin >> A[i];

    map<int, int> freq;  // map keeps keys sorted
    for (int x : A)
        freq[x]++;

    for (auto [key, val] : freq)
        cout << key << ": " << val << '\n';

    return 0;
}

```

---

## Problem: 2 (Find the First Repeating Element)

**Description:** Given an array of N integers `(1 ≤ N ≤ 10⁵)`, find the `first element` that repeats more than `once`. If there is no such element, print `-1`.

**Sample Input:**

```
7
1 5 3 4 3 5 6
```

**Sample Output:**

```
3
3 is the first element that appears again later.
```

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    int N;
    cin >> N;
    vector<int> A(N);
    for (int i = 0; i < N; ++i) {
        cin >> A[i];
    }

    unordered_map<int, int> count;
    for (int x : A) {
        count[x]++;
    }

    for (int x : A) {
        if (count[x] > 1) {
            cout << x << '\n';
            return 0;
        }
    }

    cout << -1 << '\n';
    return 0;
}
```

---

## Problem: 3 (Check if a Number is Prime)

**Description:** Given an integer `N` (where `1 <= N <= 10^6`), determine whether it is a prime number. A prime number is a number greater than 1 that has no positive divisors other than 1 and itself.

**Sample Input:**

```
17
```

**Sample Output:**

```
Yes
```

**Sample Input:**

```
15
```

**Sample Output:**

```
No
```

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

bool isPrime(int n) {
    if (n <= 1) return false;
    for (int i = 2; i <= sqrt(n); ++i) {
        if (n % i == 0) return false;
    }
    return true;
}

int main() {
    int N;
    cin >> N;

    if (isPrime(N)) {
        cout << "Yes" << endl;
    } else {
        cout << "No" << endl;
    }

    return 0;
}
```

---

## Problem: 4 (Reverse a String)

**Description:** Given a string `S`, reverse the string and print the reversed string. The length of the string `S` is between `1` and `10^5`.

**Sample Input:**

```
hello
```

**Sample Output:**

```
olleh
```

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    string S;
    cin >> S;

    // Reverse manually using two pointers (no library function)
    int left = 0, right = S.size() - 1;
    while (left < right) {
        char temp = S[left];
        S[left] = S[right];
        S[right] = temp;
        left++;
        right--;
    }

    cout << S << endl;
    return 0;
}
```

---

## Problem: 5 (Calculate Factorial)

**Description:** Given a non-negative integer N (where `0 <= N <= 12`), calculate and print its factorial. The factorial of a non-negative integer n, denoted by n!, is the product of all positive integers less than or equal to n.

**Sample Input:**

```
5
```

**Sample Output:**

```
120
```

**Solution:**

```C++
#include <iostream>
using namespace std;

int main() {
    int N;
    cin >> N;

    long long factorial = 1;
    for (int i = 1; i <= N; ++i) {
        factorial *= i;
    }

    cout << factorial << endl;
    return 0;
}
```

---

## Problem: 6 (Sum of Array Elements)

**Description:** Given an array of N integers (where `1 <= N <= 10^5` and `1 <= A[i] <= 10^9`), calculate and print the sum of all elements.

**Sample Input:**

```
5
1 2 3 4 5
```

**Sample Output:**

```
15
```

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    int N;
    cin >> N;

    long long sum = 0;  // sum can reach 10^14, so int is not enough
    for (int i = 0; i < N; ++i) {
        int x;
        cin >> x;
        sum += x;
    }

    cout << sum << endl;
    return 0;
}
```

---

## Problem: 7 (Find the Maximum Element)

**Description:** Given an array of N integers (where `1 <= N <= 10^5` and `-10^9 <= A[i] <= 10^9`), find and print the largest element.

**Sample Input:**

```
6
3 -1 7 2 9 4
```

**Sample Output:**

```
9
```

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    int N;
    cin >> N;
    vector<int> A(N);

    for (int i = 0; i < N; ++i)
        cin >> A[i];

    // Find the maximum manually (no library function)
    int maxVal = A[0];
    for (int i = 1; i < N; ++i) {
        if (A[i] > maxVal)
            maxVal = A[i];
    }

    cout << maxVal << endl;
    return 0;
}
```

---

## Problem: 8 (Check Palindrome String)

**Description:** Given a string `S` (length between `1` and `10^5`, no spaces), determine whether it reads the same forwards and backwards. Print `Yes` if it is a palindrome, otherwise print `No`.

**Sample Input:**

```
madam
```

**Sample Output:**

```
Yes
```

**Sample Input:**

```
hello
```

**Sample Output:**

```
No
```

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    string S;
    cin >> S;

    // Compare characters from both ends manually (no library function)
    bool isPalindrome = true;
    int left = 0, right = S.size() - 1;
    while (left < right) {
        if (S[left] != S[right]) {
            isPalindrome = false;
            break;
        }
        left++;
        right--;
    }

    if (isPalindrome) {
        cout << "Yes" << endl;
    } else {
        cout << "No" << endl;
    }

    return 0;
}
```

---

## Problem: 9 (Count Vowels in a String)

**Description:** Given a string `S` of lowercase English letters (length between `1` and `10^5`), count how many vowels (`a`, `e`, `i`, `o`, `u`) it contains and print the count.

**Sample Input:**

```
programming
```

**Sample Output:**

```
3
```

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    string S;
    cin >> S;

    int count = 0;
    for (char c : S) {
        if (c == 'a' || c == 'e' || c == 'i' || c == 'o' || c == 'u')
            count++;
    }

    cout << count << endl;
    return 0;
}
```

---

## Problem: 10 (Nth Fibonacci Number)

**Description:** Given an integer `N` (where `0 <= N <= 40`), print the Nth Fibonacci number. The sequence is defined as `F(0) = 0`, `F(1) = 1`, and `F(n) = F(n-1) + F(n-2)` for `n >= 2`.

**Sample Input:**

```
10
```

**Sample Output:**

```
55
```

**Solution:**

```C++
#include <iostream>
using namespace std;

int main() {
    int N;
    cin >> N;

    long long a = 0, b = 1;  // F(0), F(1)
    for (int i = 0; i < N; ++i) {
        long long next = a + b;
        a = b;
        b = next;
    }

    cout << a << endl;
    return 0;
}
```

---

## Problem: 11 (Even or Odd)

**Description:** Given an integer `N` (where `1 <= N <= 10^9`), print `Even` if it is divisible by 2, otherwise print `Odd`.

**Sample Input:**

```
7
```

**Sample Output:**

```
Odd
```

**Solution:**

```C++
#include <iostream>
using namespace std;

int main() {
    int N;
    cin >> N;

    if (N % 2 == 0)
        cout << "Even" << endl;
    else
        cout << "Odd" << endl;

    return 0;
}
```

---

## Problem: 12 (Sum of Digits)

**Description:** Given a non-negative integer `N` (where `0 <= N <= 10^18`), print the sum of its digits.

**Sample Input:**

```
12345
```

**Sample Output:**

```
15
```

**Solution:**

```C++
#include <iostream>
using namespace std;

int main() {
    long long N;
    cin >> N;

    int sum = 0;
    while (N > 0) {
        sum += N % 10;
        N /= 10;
    }

    cout << sum << endl;
    return 0;
}
```

---

## Problem: 13 (Reverse a Number)

**Description:** Given a non-negative integer `N` (where `0 <= N <= 10^9`), print the number obtained by reversing its digits. Leading zeros in the result are dropped (for example, `1200` becomes `21`).

**Sample Input:**

```
12345
```

**Sample Output:**

```
54321
```

**Solution:**

```C++
#include <iostream>
using namespace std;

int main() {
    long long N;
    cin >> N;

    long long rev = 0;
    while (N > 0) {
        rev = rev * 10 + N % 10;
        N /= 10;
    }

    cout << rev << endl;
    return 0;
}
```

---

## Problem: 14 (GCD of Two Numbers)

**Description:** Given two positive integers `A` and `B` (where `1 <= A, B <= 10^9`), print their greatest common divisor (GCD).

**Sample Input:**

```
12 18
```

**Sample Output:**

```
6
```

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    long long A, B;
    cin >> A >> B;

    // Euclidean algorithm
    while (B != 0) {
        long long temp = A % B;
        A = B;
        B = temp;
    }

    cout << A << endl;
    return 0;
}
```

---

## Problem: 15 (LCM of Two Numbers)

**Description:** Given two positive integers `A` and `B` (where `1 <= A, B <= 10^6`), print their least common multiple (LCM).

**Sample Input:**

```
4 6
```

**Sample Output:**

```
12
```

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    long long A, B;
    cin >> A >> B;

    // Find GCD manually using the Euclidean algorithm (no library function)
    long long a = A, b = B;
    while (b != 0) {
        long long temp = a % b;
        a = b;
        b = temp;
    }
    long long g = a;

    cout << (A / g) * B << endl;  // divide first to avoid overflow
    return 0;
}
```

---

## Problem: 16 (Count Even and Odd Numbers)

**Description:** Given an array of N integers (where `1 <= N <= 10^5` and `1 <= A[i] <= 10^9`), count how many are even and how many are odd.

**Sample Input:**

```
5
1 2 3 4 5
```

**Sample Output:**

```
Even: 2
Odd: 3
```

**Solution:**

```C++
#include <iostream>
using namespace std;

int main() {
    int N;
    cin >> N;

    int even = 0, odd = 0;
    for (int i = 0; i < N; ++i) {
        int x;
        cin >> x;
        if (x % 2 == 0)
            even++;
        else
            odd++;
    }

    cout << "Even: " << even << '\n';
    cout << "Odd: " << odd << '\n';
    return 0;
}
```

---

## Problem: 17 (Second Largest Element)

**Description:** Given an array of N integers (where `1 <= N <= 10^5` and `-10^9 <= A[i] <= 10^9`), print the second largest **distinct** value. If there is no such value, print `-1`.

**Sample Input:**

```
5
4 9 2 9 7
```

**Sample Output:**

```
7
```

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    int N;
    cin >> N;

    vector<int> A(N);
    for (int i = 0; i < N; ++i)
        cin >> A[i];

    // Step 1: find the largest value
    int largest = A[0];
    for (int i = 1; i < N; ++i) {
        if (A[i] > largest)
            largest = A[i];
    }

    // Step 2: among values smaller than the largest, find the biggest one
    bool found = false;
    int second = 0;
    for (int i = 0; i < N; ++i) {
        if (A[i] < largest && (!found || A[i] > second)) {
            second = A[i];
            found = true;
        }
    }

    if (found)
        cout << second << endl;
    else
        cout << -1 << endl;  // all elements are equal

    return 0;
}
```

---

## Problem: 18 (Reverse an Array)

**Description:** Given an array of N integers (where `1 <= N <= 10^5`), print the elements in reverse order, separated by spaces.

**Sample Input:**

```
5
1 2 3 4 5
```

**Sample Output:**

```
5 4 3 2 1
```

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    int N;
    cin >> N;
    vector<int> A(N);

    for (int i = 0; i < N; ++i)
        cin >> A[i];

    reverse(A.begin(), A.end());

    for (int i = 0; i < N; ++i)
        cout << A[i] << (i + 1 < N ? ' ' : '\n');

    return 0;
}
```

---

## Problem: 19 (Linear Search)

**Description:** Given an array of N integers (where `1 <= N <= 10^5`) and a target value `X`, print the 0-based index of the first occurrence of `X`. If `X` is not in the array, print `-1`.

**Sample Input:**

```
5
10 20 30 40 50
30
```

**Sample Output:**

```
2
```

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    int N;
    cin >> N;
    vector<int> A(N);

    for (int i = 0; i < N; ++i)
        cin >> A[i];

    int X;
    cin >> X;

    for (int i = 0; i < N; ++i) {
        if (A[i] == X) {
            cout << i << endl;
            return 0;
        }
    }

    cout << -1 << endl;
    return 0;
}
```

---

## Problem: 20 (Power of Two)

**Description:** Given an integer `N` (where `1 <= N <= 10^9`), determine whether it is a power of two. Print `Yes` if it is, otherwise print `No`.

**Sample Input:**

```
16
```

**Sample Output:**

```
Yes
```

**Sample Input:**

```
18
```

**Sample Output:**

```
No
```

**Solution:**

```C++
#include <iostream>
using namespace std;

int main() {
    int N;
    cin >> N;

    // A power of two has exactly one bit set, so N & (N - 1) is 0
    if (N > 0 && (N & (N - 1)) == 0)
        cout << "Yes" << endl;
    else
        cout << "No" << endl;

    return 0;
}
```

---

## Problem: 21 (Sum of First N Natural Numbers)

**Description:** Given an integer `N` (where `1 <= N <= 10^9`), print the sum `1 + 2 + ... + N`.

**Sample Input:**

```
100
```

**Sample Output:**

```
5050
```

**Solution:**

```C++
#include <iostream>
using namespace std;

int main() {
    long long N;
    cin >> N;

    cout << N * (N + 1) / 2 << endl;
    return 0;
}
```

---

## Problem: 22 (Count Primes up to N)

**Description:** Given an integer `N` (where `1 <= N <= 10^6`), print how many prime numbers are less than or equal to `N`.

**Sample Input:**

```
10
```

**Sample Output:**

```
4
```

**Explanation:** The primes up to 10 are 2, 3, 5 and 7.

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    int N;
    cin >> N;

    // Sieve of Eratosthenes
    vector<bool> isPrime(N + 1, true);
    isPrime[0] = false;
    if (N >= 1) isPrime[1] = false;

    for (long long i = 2; i * i <= N; ++i) {
        if (isPrime[i]) {
            for (long long j = i * i; j <= N; j += i)
                isPrime[j] = false;
        }
    }

    int count = 0;
    for (int i = 2; i <= N; ++i)
        if (isPrime[i]) count++;

    cout << count << endl;
    return 0;
}
```

---

## Problem: 23 (Check if Array is Sorted)

**Description:** Given an array of N integers (where `1 <= N <= 10^5`), determine whether it is sorted in non-decreasing order. Print `Yes` if it is, otherwise print `No`.

**Sample Input:**

```
5
1 2 2 4 7
```

**Sample Output:**

```
Yes
```

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    int N;
    cin >> N;
    vector<int> A(N);

    for (int i = 0; i < N; ++i)
        cin >> A[i];

    // Check manually: every element must be >= the one before it (no library function)
    bool sorted = true;
    for (int i = 1; i < N; ++i) {
        if (A[i] < A[i - 1]) {
            sorted = false;
            break;
        }
    }

    if (sorted)
        cout << "Yes" << endl;
    else
        cout << "No" << endl;

    return 0;
}
```

---

## Problem: 24 (Count Distinct Elements)

**Description:** Given an array of N integers (where `1 <= N <= 10^5` and `1 <= A[i] <= 10^9`), print the number of distinct values in it.

**Sample Input:**

```
6
1 2 2 3 3 3
```

**Sample Output:**

```
3
```

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    int N;
    cin >> N;

    unordered_set<int> seen;
    for (int i = 0; i < N; ++i) {
        int x;
        cin >> x;
        seen.insert(x);
    }

    cout << seen.size() << endl;
    return 0;
}
```

---

## Problem: 25 (Convert to Uppercase)

**Description:** Given a string `S` of lowercase English letters (length between `1` and `10^5`), print the string with every letter converted to uppercase.

**Sample Input:**

```
hello
```

**Sample Output:**

```
HELLO
```

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    string S;
    cin >> S;

    // Convert manually (no library function):
    // 'a' to 'z' are exactly 32 positions after 'A' to 'Z' in ASCII
    for (char &c : S) {
        if (c >= 'a' && c <= 'z')
            c = c - ('a' - 'A');
    }

    cout << S << endl;
    return 0;
}
```

---

## Problem: 26 (Count Occurrences of a Character)

**Description:** Given a string `S` (length between `1` and `10^5`, no spaces) and a character `C`, print how many times `C` appears in `S`.

**Sample Input:**

```
banana
a
```

**Sample Output:**

```
3
```

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    string S;
    char C;
    cin >> S >> C;

    int count = 0;
    for (char ch : S)
        if (ch == C) count++;

    cout << count << endl;
    return 0;
}
```

---

## Problem: 27 (Leap Year)

**Description:** Given a year `Y` (where `1 <= Y <= 10^4`), print `Yes` if it is a leap year, otherwise print `No`. A year is a leap year if it is divisible by 4, except for years divisible by 100 that are not divisible by 400.

**Sample Input:**

```
2024
```

**Sample Output:**

```
Yes
```

**Sample Input:**

```
1900
```

**Sample Output:**

```
No
```

**Solution:**

```C++
#include <iostream>
using namespace std;

int main() {
    int Y;
    cin >> Y;

    if ((Y % 4 == 0 && Y % 100 != 0) || Y % 400 == 0)
        cout << "Yes" << endl;
    else
        cout << "No" << endl;

    return 0;
}
```

---

## Problem: 28 (Multiplication Table)

**Description:** Given an integer `N` (where `1 <= N <= 1000`), print its multiplication table from 1 to 10, one line per multiple.

**Sample Input:**

```
5
```

**Sample Output:**

```
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
5 x 6 = 30
5 x 7 = 35
5 x 8 = 40
5 x 9 = 45
5 x 10 = 50
```

**Solution:**

```C++
#include <iostream>
using namespace std;

int main() {
    int N;
    cin >> N;

    for (int i = 1; i <= 10; ++i)
        cout << N << " x " << i << " = " << N * i << '\n';

    return 0;
}
```

---

## Problem: 29 (Check Palindrome Number)

**Description:** Given a non-negative integer `N` (where `0 <= N <= 10^9`), determine whether it reads the same forwards and backwards. Print `Yes` if it is a palindrome, otherwise print `No`.

**Sample Input:**

```
121
```

**Sample Output:**

```
Yes
```

**Sample Input:**

```
123
```

**Sample Output:**

```
No
```

**Solution:**

```C++
#include <iostream>
using namespace std;

int main() {
    long long N;
    cin >> N;

    long long original = N, rev = 0;
    while (N > 0) {
        rev = rev * 10 + N % 10;
        N /= 10;
    }

    if (original == rev)
        cout << "Yes" << endl;
    else
        cout << "No" << endl;

    return 0;
}
```

---

## Problem: 30 (Pair With Given Sum)

**Description:** Given an array of N integers (where `1 <= N <= 10^5` and `1 <= A[i] <= 10^9`) and a target sum `K` (where `1 <= K <= 2 * 10^9`), determine whether there are two elements at different positions whose sum equals `K`. Print `Yes` if such a pair exists, otherwise print `No`.

**Sample Input:**

```
4
2 7 11 15
9
```

**Sample Output:**

```
Yes
```

**Explanation:** `2 + 7 = 9`.

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    int N;
    cin >> N;
    vector<long long> A(N);

    for (int i = 0; i < N; ++i)
        cin >> A[i];

    long long K;
    cin >> K;

    unordered_set<long long> seen;
    for (long long x : A) {
        if (seen.count(K - x)) {
            cout << "Yes" << endl;
            return 0;
        }
        seen.insert(x);
    }

    cout << "No" << endl;
    return 0;
}
```

---

## Problem: 31 (Find the Second Largest Number (Single Pass))

**Description:** Given an array of N distinct integers (where `2 <= N <= 10^5` and `-10^9 <= A[i] <= 10^9`), find and print the second largest number. Solve it in a single pass over the array using only O(1) extra memory (no sorting, no extra containers).

**Sample Input:**

```
6
1 10 34 35 12 7
```

**Sample Output:**

```
34
```

**Explanation:** The largest number is 35 and the second largest is 34.

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    int N;
    cin >> N;

    long long first = LLONG_MIN, second = LLONG_MIN;  // largest and second largest so far
    for (int i = 0; i < N; ++i) {
        long long x;
        cin >> x;

        if (x > first) {
            second = first;
            first = x;
        } else if (x > second) {
            second = x;
        }
    }

    cout << second << endl;
    return 0;
}
```

---

## Problem: 32 (Find the Third Largest Number)

**Description:** Given an array of N integers (where `1 <= N <= 10^5` and `-10^9 <= A[i] <= 10^9`), find and print the third largest **distinct** value. If the array has fewer than 3 distinct values, print `-1`. Solve it in a single pass using O(1) extra memory.

**Sample Input:**

```
7
5 12 12 9 3 20 9
```

**Sample Output:**

```
9
```

**Explanation:** The distinct values in decreasing order are 20, 12, 9, 5, 3, so the third largest is 9.

**Sample Input:**

```
4
7 7 3 3
```

**Sample Output:**

```
-1
```

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    int N;
    cin >> N;

    // Three largest distinct values seen so far (LLONG_MIN means "not found yet")
    long long first = LLONG_MIN, second = LLONG_MIN, third = LLONG_MIN;
    for (int i = 0; i < N; ++i) {
        long long x;
        cin >> x;

        if (x == first || x == second || x == third)
            continue;  // skip duplicates

        if (x > first) {
            third = second;
            second = first;
            first = x;
        } else if (x > second) {
            third = second;
            second = x;
        } else if (x > third) {
            third = x;
        }
    }

    if (third == LLONG_MIN)
        cout << -1 << endl;
    else
        cout << third << endl;

    return 0;
}
```

---

## Problem: 33 (Shortest Path in a Grid (BFS))

**Description:** You are given a grid with `R` rows and `C` columns (where `1 <= R, C <= 1000`). Each cell is one of:

- `.` an open cell
- `#` a wall (cannot be entered)
- `S` the start cell (exactly one)
- `E` the end cell (exactly one)

In one move you can go up, down, left or right to a neighbouring open cell (`S` and `E` are also open). Print the minimum number of moves needed to get from `S` to `E`. If `E` cannot be reached, print `-1`.

**Sample Input:**

```
4 4
S..#
##.#
....
.##E
```

**Sample Output:**

```
6
```

**Explanation:** One shortest path is: `(0,0) -> (0,1) -> (0,2) -> (1,2) -> (2,2) -> (2,3) -> (3,3)`.

**Sample Input:**

```
2 2
S#
#E
```

**Sample Output:**

```
-1
```

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

struct Cell {
    int row, col;
};

int main() {
    int R, C;
    cin >> R >> C;

    vector<string> grid(R);
    Cell start, end;

    // Read the grid and remember where S and E are
    for (int i = 0; i < R; ++i) {
        cin >> grid[i];
        for (int j = 0; j < C; ++j) {
            if (grid[i][j] == 'S') start = {i, j};
            if (grid[i][j] == 'E') end = {i, j};
        }
    }

    // dist[i][j] = moves needed to reach (i, j) from S, -1 means not reached yet
    vector<vector<int>> dist(R, vector<int>(C, -1));

    queue<Cell> q;
    dist[start.row][start.col] = 0;
    q.push(start);

    // The 4 moves: up, down, left, right
    int moveRow[4] = {-1, 1, 0, 0};
    int moveCol[4] = {0, 0, -1, 1};

    // BFS: cells closer to S are always processed first,
    // so the first time we reach a cell is the shortest way to it
    while (!q.empty()) {
        Cell cur = q.front();
        q.pop();

        for (int d = 0; d < 4; ++d) {
            int newRow = cur.row + moveRow[d];
            int newCol = cur.col + moveCol[d];

            // Skip cells outside the grid
            if (newRow < 0 || newRow >= R || newCol < 0 || newCol >= C)
                continue;
            // Skip walls
            if (grid[newRow][newCol] == '#')
                continue;
            // Skip cells we have already reached
            if (dist[newRow][newCol] != -1)
                continue;

            dist[newRow][newCol] = dist[cur.row][cur.col] + 1;
            q.push({newRow, newCol});
        }
    }

    // If E was never reached, dist is still -1
    cout << dist[end.row][end.col] << endl;
    return 0;
}
```

---

## Problem: 34 (Count the Number of Islands (DFS))

**Description:** You are given a grid with `R` rows and `C` columns (where `1 <= R, C <= 100`). Each cell is either `1` (land) or `0` (water). An island is a group of land cells connected horizontally or vertically (up, down, left, right). Cells that touch only diagonally are **not** connected. Print the number of islands in the grid.

**Sample Input:**

```
5 5
11000
11000
00100
00011
00011
```

**Sample Output:**

```
3
```

**Explanation:** The islands are the 2x2 block at the top-left, the single cell in the middle, and the 2x2 block at the bottom-right. The middle cell touches the bottom-right block only diagonally, so it is a separate island.

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int R, C;
vector<string> grid;

// Visit every land cell connected to (r, c) and mark it as water
void dfs(int r, int c) {
    if (r < 0 || r >= R || c < 0 || c >= C) return;
    if (grid[r][c] != '1') return;

    grid[r][c] = '0';  // mark as visited

    dfs(r - 1, c);
    dfs(r + 1, c);
    dfs(r, c - 1);
    dfs(r, c + 1);
}

int main() {
    cin >> R >> C;
    grid.resize(R);
    for (int i = 0; i < R; ++i)
        cin >> grid[i];

    int islands = 0;
    for (int i = 0; i < R; ++i) {
        for (int j = 0; j < C; ++j) {
            if (grid[i][j] == '1') {
                islands++;   // found a new island
                dfs(i, j);   // sink the whole island
            }
        }
    }

    cout << islands << endl;
    return 0;
}
```

---


## Problem: 35 (Minimum Coin Change (Dynamic Programming))

**Description:** You are given `N` coin denominations (where `1 <= N <= 100`) and a target amount `S` (where `0 <= S <= 10000`). You have an unlimited supply of each coin. Print the minimum number of coins needed to make exactly `S`. If it is impossible, print `-1`.

**Sample Input:**

```
3 11
1 2 5
```

**Sample Output:**

```
3
```

**Explanation:** `11 = 5 + 5 + 1`, which uses 3 coins. No combination of fewer coins sums to 11.

**Approach:** Let `dp[x]` be the minimum number of coins needed to make amount `x`. Base case: `dp[0] = 0`. For each amount `x`, try every coin `c <= x`: `dp[x] = min(dp[x], dp[x - c] + 1)`. Time complexity is `O(N * S)` and space is `O(S)`.

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n, s;
    cin >> n >> s;

    vector<int> coins(n);
    for (int i = 0; i < n; ++i)
        cin >> coins[i];

    const int INF = INT_MAX / 2;
    vector<int> dp(s + 1, INF);
    dp[0] = 0;  // 0 coins needed to make amount 0

    for (int x = 1; x <= s; ++x) {
        for (int c : coins) {
            if (c <= x && dp[x - c] + 1 < dp[x])
                dp[x] = dp[x - c] + 1;
        }
    }

    cout << (dp[s] >= INF ? -1 : dp[s]) << endl;
    return 0;
}
```

---

## Problem: 36 (Shortest Path in a Weighted Graph (Dijkstra))

**Description:** You are given an undirected weighted graph with `N` nodes (numbered `1` to `N`) and `M` edges, where `1 <= N <= 100000`, `0 <= M <= 200000`, and each edge weight `w` satisfies `1 <= w <= 1000000`. Print the shortest distance from node `1` to node `N`. If node `N` is not reachable from node `1`, print `-1`.

**Sample Input:**

```
5 6
1 2 2
1 3 4
2 3 1
2 4 7
3 5 3
4 5 1
```

**Sample Output:**

```
6
```

**Explanation:** The shortest path is `1 -> 2 -> 3 -> 5` with cost `2 + 1 + 3 = 6`. The direct route `1 -> 3 -> 5` costs `7`, and `1 -> 2 -> 4 -> 5` costs `10`.

**Approach:** Dijkstra's algorithm with a min-priority queue. Keep `dist[v]`, the best known distance to each node. Repeatedly pop the node with the smallest distance, and relax each of its edges: if `dist[u] + w < dist[v]`, update `dist[v]` and push it. Stale queue entries are skipped. This works because all weights are positive. Time complexity is `O((N + M) log N)`.

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n, m;
    cin >> n >> m;

    vector<vector<pair<int, int>>> adj(n + 1);  // (neighbor, weight)
    for (int i = 0; i < m; ++i) {
        int u, v, w;
        cin >> u >> v >> w;
        adj[u].push_back({v, w});
        adj[v].push_back({u, w});
    }

    const long long INF = LLONG_MAX;
    vector<long long> dist(n + 1, INF);
    priority_queue<pair<long long, int>,
                   vector<pair<long long, int>>,
                   greater<pair<long long, int>>> pq;

    dist[1] = 0;
    pq.push({0, 1});

    while (!pq.empty()) {
        auto [d, u] = pq.top();
        pq.pop();

        if (d > dist[u]) continue;  // stale entry

        for (auto [v, w] : adj[u]) {
            if (dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
                pq.push({dist[v], v});
            }
        }
    }

    cout << (dist[n] == INF ? -1 : dist[n]) << endl;
    return 0;
}
```
<!--  -->
---

## Problem: 37 (Elements With At Least Two Greater Elements)

**Description:** You are given an array `arr[]` of `N` **distinct** integers (where `1 <= N <= 10^5` and `-10^9 <= arr[i] <= 10^9`). Print all elements that have at least two greater elements in the array, in ascending order. If no such element exists, print nothing.

**Sample Input:**

```
5
2 8 7 1 5
```

**Sample Output:**

```
1 2 5
```

**Explanation:** `1` has four greater elements, `2` has three, and `5` has two (`7` and `8`). `7` has only one greater element (`8`) and `8` has none, so they are not printed.

**Approach:** Since all elements are distinct, an element has at least two greater elements exactly when it is **not** one of the two largest elements. Sort the array in ascending order using a hand-written merge sort (no library function). The last two elements are the two largest, so print every element before them. Time complexity is `O(N log N)`.

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

// Merge sort: sorts arr[left..right] in ascending order
void mergeSort(vector<int> &arr, vector<int> &temp, int left, int right) {
    if (left >= right) return;

    int mid = (left + right) / 2;
    mergeSort(arr, temp, left, mid);       // sort the left half
    mergeSort(arr, temp, mid + 1, right);  // sort the right half

    // Merge the two sorted halves into temp
    int i = left, j = mid + 1, k = left;
    while (i <= mid && j <= right) {
        if (arr[i] <= arr[j])
            temp[k++] = arr[i++];
        else
            temp[k++] = arr[j++];
    }
    while (i <= mid)   temp[k++] = arr[i++];
    while (j <= right) temp[k++] = arr[j++];

    // Copy the merged result back
    for (int x = left; x <= right; ++x)
        arr[x] = temp[x];
}

int main() {
    int N;
    cin >> N;

    vector<int> arr(N), temp(N);
    for (int i = 0; i < N; ++i)
        cin >> arr[i];

    mergeSort(arr, temp, 0, N - 1);  // ascending order

    // The last two elements are the two largest, so skip them
    for (int i = 0; i < N - 2; ++i)
        cout << arr[i] << " ";

    cout << endl;
    return 0;
}
```

---

## Problem: 38 (Segregate Even and Odd Numbers)

**Description:** You are given an array `arr[]` of `N` integers (where `1 <= N <= 1000` and `-10^9 <= arr[i] <= 10^9`). Rearrange it so that all even elements come first in ascending order, followed by all odd elements in ascending order. Print the rearranged array.

**Sample Input:**

```
7
12 34 45 9 8 90 3
```

**Sample Output:**

```
8 12 34 90 3 9 45
```

**Explanation:** The even elements are `12 34 8 90`, which sorted give `8 12 34 90`. The odd elements are `45 9 3`, which sorted give `3 9 45`. Evens come first, then odds.

**Approach:** Sort the whole array in ascending order with bubble sort (no library function). Bubble sort repeatedly compares neighbouring elements and swaps them if they are in the wrong order, so the largest value "bubbles" to the end after each round. Then make one pass that prints the even elements, followed by a second pass that prints the odd elements. Because the array is already sorted, each group comes out in ascending order. An element is odd when `x % 2 != 0`, which also works for negative numbers. Time complexity is `O(N^2)`, which is fine for `N <= 1000`.

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    int N;
    cin >> N;

    vector<int> arr(N);
    for (int i = 0; i < N; ++i)
        cin >> arr[i];

    // Bubble sort: after each round the largest remaining value moves to the end
    for (int i = 0; i < N - 1; ++i) {
        for (int j = 0; j < N - 1 - i; ++j) {
            if (arr[j] > arr[j + 1]) {
                int temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
            }
        }
    }

    // First pass: print the even elements
    for (int i = 0; i < N; ++i) {
        if (arr[i] % 2 == 0)
            cout << arr[i] << " ";
    }

    // Second pass: print the odd elements
    for (int i = 0; i < N; ++i) {
        if (arr[i] % 2 != 0)
            cout << arr[i] << " ";
    }

    cout << endl;
    return 0;
}
```

---

## Problem: 39 (Last Remaining Coin (Greedy Game))

**Description:** You are given an array `arr[]` of `N` integers (where `1 <= N <= 10^5` and `1 <= arr[i] <= 10^9`), representing the values of coins arranged in a row. Two players pick coins alternately. On each turn, a player takes a coin from either the beginning or the end of the row. Both players are greedy: they always take the larger of the two end coins. The game continues until only one coin remains. Print the value of the last remaining coin.

**Sample Input:**

```
5
5 3 1 6 9
```

**Sample Output:**

```
1
```

**Explanation:** Players always pick the larger end coin. Pick `9` -> `[5, 3, 1, 6]`, pick `6` -> `[5, 3, 1]`, pick `5` -> `[3, 1]`, pick `3` -> `[1]`. The last coin is `1`.

**Sample Input:**

```
4
5 9 2 5
```

**Sample Output:**

```
2
```

**Explanation:** Pick `5` -> `[9, 2, 5]`, pick `9` -> `[2, 5]`, pick `5` -> `[2]`. The last coin is `2`.

**Approach:** Since both players follow the same greedy rule, it does not matter who is playing. Simply simulate the game with two pointers, `left` and `right`. While more than one coin remains, remove the larger of `arr[left]` and `arr[right]` by moving that pointer inward. When `left == right`, that single coin is the answer. If the two end coins are equal, taking either one gives the same final coin, so the code takes the left one. Time complexity is `O(N)` and space is `O(1)` beyond the input array.

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    int N;
    cin >> N;

    vector<int> arr(N);
    for (int i = 0; i < N; ++i)
        cin >> arr[i];

    int left = 0, right = N - 1;

    // Remove the larger end coin until only one coin is left
    while (left < right) {
        if (arr[left] >= arr[right])
            left++;    // take the left coin
        else
            right--;   // take the right coin
    }

    cout << arr[left] << endl;
    return 0;
}
```

---

## Problem: 40 (Maximum Product of Two Elements)

**Description:** You are given an array `arr[]` of `N` non-negative integers (where `2 <= N <= 10^7` and `0 <= arr[i] <= 10^9`). Find and print the maximum product of any two elements of the array.

**Sample Input:**

```
6
1 4 3 6 7 0
```

**Sample Output:**

```
42
```

**Explanation:** `6` and `7` give the maximum product, `6 * 7 = 42`.

**Sample Input:**

```
5
1 100 42 4 23
```

**Sample Output:**

```
4200
```

**Explanation:** `42` and `100` give the maximum product, `42 * 100 = 4200`.

**Approach:** All numbers are non-negative, so the product of two numbers is largest when both numbers are as large as possible. That means the answer is `largest * second largest`. Find the two largest values in a single pass, without sorting and without storing the array. For each number `x`: if `x` is bigger than `first`, then `first` becomes the new `second` and `x` becomes the new `first`; otherwise, if `x` is bigger than `second`, `x` becomes the new `second`. Two equal values count as two different elements, so `[5, 5]` gives `25`. The product can reach `10^9 * 10^9 = 10^18`, which fits in `long long`. Time complexity is `O(N)` and space is `O(1)`.

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    int N;
    scanf("%d", &N);  // scanf is fast, which matters because N can be 10^7

    long long first = 0, second = 0;  // the two largest values so far

    for (int i = 0; i < N; ++i) {
        long long x;
        scanf("%lld", &x);

        if (x > first) {
            second = first;  // old largest becomes second largest
            first = x;
        } else if (x > second) {
            second = x;
        }
    }

    printf("%lld\n", first * second);
    return 0;
}
```

---

## Problem: 41 (Good or Bad String (Wildcard '?'))

**Description:** You are given a string `s` of length `N` (where `1 <= N <= 100000`) made of lowercase English letters and the wildcard character `?`. A `?` can be replaced by any lowercase letter. The vowels are `a, e, i, o, u`; every other lowercase letter is a consonant.

The string is **BAD** if it is possible to replace every `?` so that the resulting string contains **more than 3 consonants together** (4 or more consonants in a row) or **more than 5 vowels together** (6 or more vowels in a row). Otherwise the string is **GOOD**.

Print `true` if the string is GOOD, and `false` if it is BAD.

**Sample Input:**

```
aeioup??
```

**Sample Output:**

```
true
```

**Explanation:** The vowels `aeiou` are exactly 5 in a row, and `p` is a consonant, so they can never reach 6. After `p` there are only 2 more characters, so at most `p??` = 3 consonants in a row, which never exceeds the limit. No replacement makes the string BAD, so it is GOOD.

**Sample Input:**

```
bcd?
```

**Sample Output:**

```
false
```

**Explanation:** Replacing `?` with a consonant, for example `bcdb`, gives 4 consonants in a row, which exceeds 3. Such a replacement exists, so the string is BAD.

**Approach:** Every `?` can be chosen independently, so a `?` can act as a consonant **or** as a vowel, whichever helps make the string bad. Walk through the string once and keep two counters:

- `consRun`: the length of the current run of characters that **can be** consonants (a consonant or `?`).
- `vowelRun`: the length of the current run of characters that **can be** vowels (a vowel or `?`).

For each character, a consonant increases `consRun` and resets `vowelRun` to `0`; a vowel does the opposite; a `?` increases both. If `consRun` reaches `4` or `vowelRun` reaches `6` at any point, we can choose the `?` characters in that run to create the bad pattern, so the answer is `false`. If the whole string is scanned without that happening, the answer is `true`. Time complexity is `O(N)` and space is `O(1)`.

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    string s;
    cin >> s;

    int consRun = 0;   // current run of characters that can be consonants
    int vowelRun = 0;  // current run of characters that can be vowels
    bool good = true;

    for (int i = 0; i < (int)s.size(); ++i) {
        char c = s[i];

        if (c == '?') {
            // '?' can be either, so it extends both runs
            consRun++;
            vowelRun++;
        } else if (c == 'a' || c == 'e' || c == 'i' || c == 'o' || c == 'u') {
            vowelRun++;
            consRun = 0;   // a vowel breaks the consonant run
        } else {
            consRun++;
            vowelRun = 0;  // a consonant breaks the vowel run
        }

        // More than 3 consonants or more than 5 vowels together is possible
        if (consRun > 3 || vowelRun > 5) {
            good = false;
            break;
        }
    }

    if (good)
        cout << "true" << endl;
    else
        cout << "false" << endl;

    return 0;
}
```

---

## Problem: 42 (Sharing Funny Stories (Minimum Messages))

**Description:** There are `n` students in a class (where `1 <= n <= 10^5`). Each student starts with a different funny story. They share stories by sending electronic messages. A sender includes **all** the stories he or she knows at the time the message is sent, and each message has exactly one receiver. Print the minimum number of messages needed so that every student knows all the stories.

**Sample Input:**

```
2
```

**Sample Output:**

```
2
```

**Explanation:** Student 1 sends a message to Student 2, then Student 2 sends a message to Student 1. A total of 2 messages are sent.

**Sample Input:**

```
1
```

**Sample Output:**

```
0
```

**Explanation:** There is only one student and he or she already knows the only story, so no message is needed.

**Approach:** The answer is `2 * n - 2`. This also gives `0` for `n = 1`.

- **Upper bound (it can be done with `2n - 2` messages):** Pick student 1 as the collector. Students `2, 3, ..., n` each send one message to student 1. Now student 1 knows every story (`n - 1` messages). Then student 1 sends one message to each of the other `n - 1` students, who now receive every story (`n - 1` messages). Total `2n - 2`.
- **Lower bound (it cannot be done with fewer):** Look at the first moment when some student knows all `n` stories. Every other student's story had to leave that student, so at least `n - 1` different students have sent a message by then. At that moment nobody else knows everything yet, so each of the other `n - 1` students must still receive at least one more message. That is at least `(n - 1) + (n - 1) = 2n - 2` messages.

Time complexity is `O(1)`.

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin >> n;

    // n - 1 messages to collect all stories at one student,
    // then n - 1 messages to send everything back out
    cout << 2 * n - 2 << endl;
    return 0;
}
```

---

## Problem: 43 (Spider Climbing a Well)

**Description:** You are given three integers `h`, `u` and `d`: the height of a well, the distance a spider climbs in each step, and the distance it slips back after each step (where `50 <= h <= 1000`, `1 <= u <= 100` and `0 <= d < u`). In every step the spider first climbs `u` units. If it reaches or goes past the top of the well after climbing, it escapes immediately and does **not** slip back. Otherwise it slips down `d` units. Print the minimum number of steps the spider needs to escape. If it can never escape, print `-1`.

**Sample Input:**

```
200 50 1
```

**Sample Output:**

```
5
```

**Explanation:**

```
Step 1: 0   -> 50  -> 49
Step 2: 49  -> 99  -> 98
Step 3: 98  -> 148 -> 147
Step 4: 147 -> 197 -> 196
Step 5: 196 -> 246 (escapes)
```

**Sample Input:**

```
100 5 3
```

**Sample Output:**

```
49
```

**Explanation:** After each completed step the spider gains `u - d = 2` units. After 48 steps it is at height `96`. On the 49th step it climbs from `96` to `101`, reaches the top and escapes without slipping back.

**Approach:** Simulate the spider step by step. Keep its current height `pos` and a step counter. In each step, add `u` to `pos` and count the step. If `pos >= h`, the spider has escaped, so stop and print the number of steps. Otherwise subtract `d` and continue. Since `d < u`, the spider gains at least 1 unit each step, so it always escapes within `h` steps. The check `u <= d` is kept only for safety: if the spider cannot climb past what it slips and cannot escape in the very first step, print `-1`. Time complexity is `O(h)`.

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    int h, u, d;
    cin >> h >> u >> d;

    // The spider never makes progress if it slips back as much as it climbs
    if (u <= d && u < h) {
        cout << -1 << endl;
        return 0;
    }

    int pos = 0;    // current height of the spider
    int steps = 0;  // number of steps taken

    while (true) {
        steps++;
        pos += u;      // climb

        if (pos >= h)  // reached the top, escapes without slipping
            break;

        pos -= d;      // slips back
    }

    cout << steps << endl;
    return 0;
}
```

---

## Problem: 44 (Smallest Subarray With Sum Greater Than X)

**Description:** You are given an integer `x` and an array `arr[]` of `N` integers (where `1 <= x, N <= 10^5` and `0 <= arr[i] <= 10^4`). Find the length of the smallest **subarray** (a block of consecutive elements) whose sum is **strictly greater** than `x`. If no such subarray exists, print `0`.

**Sample Input:**

```
51 6
1 4 45 6 0 19
```

**Sample Output:**

```
3
```

**Explanation:** The smallest subarray with a sum greater than `51` is `[4, 45, 6]`, whose sum is `55` and whose length is `3`.

**Sample Input:**

```
100 5
1 10 5 2 7
```

**Sample Output:**

```
0
```

**Explanation:** The sum of the whole array is only `25`, so no subarray has a sum greater than `100`. The answer is `0`.

**Approach:** Use a **sliding window** with two pointers, `left` and `right`, and the sum of the elements inside the window. Because every number is non-negative, adding an element never decreases the sum and removing one never increases it.

1. Move `right` forward one element at a time, adding `arr[right]` to the window sum.
2. While the window sum is greater than `x`, the window is a valid answer, so save its length if it is the smallest so far. Then try to make it shorter by removing `arr[left]` from the sum and moving `left` forward.
3. When `right` reaches the end, the saved smallest length is the answer. If no window was ever valid, print `0`.

Each pointer only moves forward, so every element is added once and removed at most once. Time complexity is `O(N)` and space is `O(1)` beyond the array. The sum can reach `10^5 * 10^4 = 10^9`, so it is stored in `long long`.

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    long long x;
    int N;
    cin >> x >> N;

    vector<int> arr(N);
    for (int i = 0; i < N; ++i)
        cin >> arr[i];

    int best = N + 1;      // smallest valid length found so far (N + 1 = none yet)
    long long sum = 0;     // sum of the current window
    int left = 0;

    for (int right = 0; right < N; ++right) {
        sum += arr[right];  // extend the window to the right

        // While the window is valid, record it and try to shrink it from the left
        while (sum > x) {
            int length = right - left + 1;
            if (length < best)
                best = length;

            sum -= arr[left];
            left++;
        }
    }

    if (best == N + 1)
        cout << 0 << endl;   // no subarray has a sum greater than x
    else
        cout << best << endl;

    return 0;
}
```

---

## Problem: 45 (Smallest Substring Containing 0, 1 and 2)

**Description:** You are given a string `s` of length `N` (where `1 <= N <= 10^5`) that consists only of the characters `'0'`, `'1'` and `'2'`. Find the length of the smallest **substring** (a block of consecutive characters) that contains all three characters at least once. If no such substring exists, print `-1`.

**Sample Input:**

```
10212
```

**Sample Output:**

```
3
```

**Explanation:** The substring `102` is the shortest one that contains `0`, `1` and `2`, so the answer is `3`.

**Sample Input:**

```
12121
```

**Sample Output:**

```
-1
```

**Explanation:** The character `0` does not appear in the string, so no substring can contain all three characters. The answer is `-1`.

**Approach:** Walk through the string once and remember the **last position** where each of the characters `0`, `1` and `2` was seen. Store them in `last[0]`, `last[1]` and `last[2]`, all starting at `-1` (meaning "not seen yet").

At each position `i`, first update `last[s[i] - '0'] = i`. Then, if all three characters have been seen (none of them is `-1`), the shortest substring that **ends at `i`** and contains all three starts at the smallest of the three last positions. Its length is `i - min(last[0], last[1], last[2]) + 1`. Keep the smallest such length over the whole string. If no length was ever found, print `-1`.

For example, with `10212` at `i = 2` (character `2`): `last = {1, 0, 2}`, the smallest is `0`, so the length is `2 - 0 + 1 = 3`. Time complexity is `O(N)` and space is `O(1)`.

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    string s;
    cin >> s;
    int N = s.size();

    int last[3] = {-1, -1, -1};  // last position of '0', '1' and '2' (-1 = not seen)
    int best = N + 1;            // smallest length found so far (N + 1 = none yet)

    for (int i = 0; i < N; ++i) {
        last[s[i] - '0'] = i;  // update the last position of this character

        // Check that all three characters have appeared
        if (last[0] != -1 && last[1] != -1 && last[2] != -1) {
            // The substring must start at the earliest of the three last positions
            int start = last[0];
            if (last[1] < start) start = last[1];
            if (last[2] < start) start = last[2];

            int length = i - start + 1;
            if (length < best)
                best = length;
        }
    }

    if (best == N + 1)
        cout << -1 << endl;
    else
        cout << best << endl;

    return 0;
}
```

---

## Problem: 46 (Inorder Traversal of a Binary Tree)

**Description:** You are given a binary tree in **level-order** form (level by level, left to right), where the letter `N` means "no node here". The tree has between `1` and `30000` nodes and each node value satisfies `0 <= data <= 100000`. Print the **inorder traversal** of the tree.

An inorder traversal first visits the left child (including its entire subtree), then the node itself, and finally the right child (including its entire subtree).

**Input format:** The first line contains `M`, the number of entries in the level-order list (nodes and `N`s). The second line contains the `M` entries.

**Sample Input:**

```
5
1 2 3 4 5
```

**Sample Output:**

```
4 2 5 1 3
```

**Explanation:** The tree looks like this:

```
      1
     / \
    2   3
   / \
  4   5
```

For node `1`, first visit the left subtree (`4 2 5`), then `1`, then the right subtree (`3`). The result is `4 2 5 1 3`.

**Sample Input:**

```
10
8 1 5 N 7 10 6 N 10 6
```

**Sample Output:**

```
1 7 10 8 6 10 5 6
```

**Explanation:** The tree looks like this:

```
        8
       / \
      1   5
       \ / \
       7 10  6
        \ /
        10 6
```

Here node `1` has no left child, and its right child is `7`, whose right child is `10`. Node `5` has left child `10` (whose left child is `6`) and right child `6`. The inorder traversal is `1 7 10 8 6 10 5 6`.

**Approach:** There are two parts.

1. **Build the tree from the level-order list.** Number the entries `0, 1, 2, ...` and use the entry's index as the node's id. Keep arrays `leftChild[]` and `rightChild[]` (`-1` means no child). Use a queue: start with the root (entry `0`). For each node taken from the queue, the next entry is its left child and the entry after that is its right child. If an entry is a number, create the child and push it into the queue; if it is `N`, there is no child.
2. **Run the inorder traversal** with a recursive function: visit the left child, print the node, then visit the right child. Each node is visited exactly once.

Time complexity is `O(M)` and space is `O(M)`. The recursion depth is at most the height of the tree, which is at most `30000` for a tree that is a single long chain. That is safe for normal stack limits.

**Solution:**

```C++
#include <bits/stdc++.h>
using namespace std;

vector<int> value;       // value[i] = data of node i
vector<int> leftChild;   // leftChild[i] = index of the left child, -1 if none
vector<int> rightChild;  // rightChild[i] = index of the right child, -1 if none

// Inorder: left subtree, then the node, then the right subtree
void inorder(int node) {
    if (node == -1) return;

    inorder(leftChild[node]);
    cout << value[node] << " ";
    inorder(rightChild[node]);
}

int main() {
    int M;
    cin >> M;

    vector<string> token(M);
    for (int i = 0; i < M; ++i)
        cin >> token[i];

    value.assign(M, 0);
    leftChild.assign(M, -1);
    rightChild.assign(M, -1);

    // Build the tree level by level using a queue
    value[0] = stoi(token[0]);
    queue<int> q;
    q.push(0);

    int pos = 1;  // next entry in the list to use
    while (!q.empty() && pos < M) {
        int cur = q.front();
        q.pop();

        // Left child
        if (token[pos] != "N") {
            value[pos] = stoi(token[pos]);
            leftChild[cur] = pos;
            q.push(pos);
        }
        pos++;

        // Right child
        if (pos < M) {
            if (token[pos] != "N") {
                value[pos] = stoi(token[pos]);
                rightChild[cur] = pos;
                q.push(pos);
            }
            pos++;
        }
    }

    inorder(0);
    cout << endl;
    return 0;
}
```

---

---
