# Problem Solutions

| | |
|---|---|
| **Name** | Md Jahidul Islam |
| **Student ID** | IT24018 |
| **Department** | YOUR DEPARTMENT HERE |
| **University** | Mawlana Bhashani Science and Technology University |
| **GitHub** | https://github.com/mohammadjahidulislam |

## Problem 1: Palindrome Machine

### Problem

Given a string `S`, add the minimum number of characters (at any position) to make it a palindrome. If several palindromes can be built with that minimum number of additions, output the lexicographically smallest one. For each test case print `Case t: N Y`, where `Y` is the resulting palindrome and `N = |Y| - |S|`.

### Approach (Dynamic Programming)

`dp[i][j]` = the shortest, lexicographically smallest palindrome that can be built from the substring `s[i..j]`.

- If `i == j`: `dp[i][j] = s[i]`
- If `s[i] == s[j]`, one candidate is `s[i] + dp[i+1][j-1] + s[j]`
- Two more candidates are always considered:
  - `s[i] + dp[i+1][j] + s[i]`
  - `s[j] + dp[i][j-1] + s[j]`
- Pick the shortest candidate; on a tie, pick the lexicographically smallest.
- Answer: `Y = dp[0][n-1]`, `N = |Y| - n`

**Complexity:** about O(n^2) states, each with O(n) string work (n <= 100, T <= 2000).

### Sample

Input:

```
4
ab
aba
abcd
bca
```

Output:

```
Case 1: 1 aba
Case 2: 0 aba
Case 3: 3 abcdcba
Case 4: 2 abcba
```

### Java Solution

```java
import java.util.*;

public class Main {

    static boolean better(String a, String b) {
        if (a.length() != b.length()) return a.length() < b.length();
        return a.compareTo(b) < 0;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int T = Integer.parseInt(sc.next().trim());
        StringBuilder out = new StringBuilder();

        for (int tc = 1; tc <= T; tc++) {
            String s = sc.next();
            int n = s.length();
            String[][] dp = new String[n + 2][n + 2];

            for (int len = 1; len <= n; len++) {
                for (int i = 0; i + len - 1 < n; i++) {
                    int j = i + len - 1;

                    if (len == 1) {
                        dp[i][j] = String.valueOf(s.charAt(i));
                        continue;
                    }

                    String best = null;

                    if (s.charAt(i) == s.charAt(j)) {
                        String inner = (len == 2) ? "" : dp[i + 1][j - 1];
                        best = s.charAt(i) + inner + s.charAt(j);
                    }

                    String c1 = s.charAt(i) + dp[i + 1][j] + s.charAt(i);
                    if (best == null || better(c1, best)) best = c1;

                    String c2 = s.charAt(j) + dp[i][j - 1] + s.charAt(j);
                    if (better(c2, best)) best = c2;

                    dp[i][j] = best;
                }
            }

            String Y = dp[0][n - 1];
            out.append("Case ").append(tc).append(": ")
               .append(Y.length() - n).append(" ").append(Y).append("\n");
        }

        System.out.print(out);
    }
}
```

### C++ Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

static string dp[101][101];

static bool better(const string &a, const string &b) {
    if (a.size() != b.size()) return a.size() < b.size();
    return a < b;
}

int main() {
    int T;
    cin >> T;
    for (int tc = 1; tc <= T; tc++) {
        string s;
        cin >> s;
        int n = s.size();

        for (int len = 1; len <= n; len++) {
            for (int i = 0; i + len - 1 < n; i++) {
                int j = i + len - 1;
                if (len == 1) {
                    dp[i][j] = string(1, s[i]);
                    continue;
                }
                string best;
                bool has = false;

                if (s[i] == s[j]) {
                    string inner = (len == 2) ? "" : dp[i + 1][j - 1];
                    best = s[i] + inner + s[j];
                    has = true;
                }
                string c1 = s[i] + dp[i + 1][j] + s[i];
                if (!has || better(c1, best)) { best = c1; has = true; }

                string c2 = s[j] + dp[i][j - 1] + s[j];
                if (better(c2, best)) best = c2;

                dp[i][j] = best;
            }
        }

        const string &Y = dp[0][n - 1];
        cout << "Case " << tc << ": " << (int)(Y.size() - n) << " " << Y << "\n";
    }
    return 0;
}
```

---

## Problem 2

### Problem

PASTE THE PROBLEM STATEMENT HERE (input format, output format, constraints).

### Sample

Input:

```
PASTE SAMPLE INPUT
```

Output:

```
PASTE SAMPLE OUTPUT
```

### Java Solution

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner s = new Scanner(System.in);
        int t = s.nextInt();
        StringBuilder sb = new StringBuilder();
        while (t-- > 0) {
            int l = s.nextInt(), r = s.nextInt(), n = r - l + 1;
            int ans;
            if (l > 0 || r < 0) ans = n - 1;
            else if (-l == r) ans = 0;
            else ans = n - 2 * Math.min(-l, r) - 2;
            sb.append(ans).append("\n");
        }
        System.out.print(sb);
    }
}
```


<img width="1690" height="472" alt="image" src="https://github.com/user-attachments/assets/67bd795c-a174-494c-be1d-fdb8bf734ccb" />






