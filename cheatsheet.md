## cheatsheet. 

### 一、不定行输入  
```python
while True:
    try:
        #正常读取
    except EOFError:
       break
```

```python
import sys
for line in sys.stdin:
    line = line.strip
    #处理每一行
```
或
```python
import sys
data = sys.stdin.read()
lines = data.splitlines()
for line in lines:
    #处理每一行
```

### 二、可变对象与不可变对象
可变对象：列表，字典，集合
不可变对象：整数、浮点数、元组、字符串等
可变对象作为参数可在函数内被修改影响外部变量

### 三、二分查找
array单调增加，寻找从左往右第一个函数值>x的元素
```python
def bisect_strict_first(a,key):
    lo,hi = 0,len(a)
    while lo < hi:
        mid = (lo + hi)//2
        if key(a[mid]) > x:
            hi = mid
        else:
            lo = mid + 1
    return lo
```
函数值>=x
```python
def bisect_strict_first(a,key):
    lo,hi = 0,len(a)
    while lo < hi:
        mid = (lo + hi)//2
        if key(a[mid]) < x:
            hi = mid + 1
        else:
            lo = mid
    return lo
```

### 四、并查集
```python
class UnionFind:
    def __init__(self,size):
        self.parent = list(range(size))
        self.rank = [1] * size
    def find(self,x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]
    def union(self,x,y):
        root_x = self.find(x)
        root_y = self.find(y)
        if root_x == root_y:
            return False
        if self.rank[root_x] < self.rank[root_y]:
            self.parent[root_x] = root_y
        elif self.rank[root_x] > self.rank[root_y]:
            self.parent[root_y] = root_x
        else:
            self.parent[root_y] = root_x
            self.rank[root_x]+=1
        return True
    def is_connected(self,x,y):
        return self.find(x) == self.find(y)
```

### 五、双指针
1. 相向（判断是否回文）
```python
def is_palindrome(s):
    s = ''.join([c.lower() for c in s if c.isalnum()])
    left = 0
    right = len(s) - 1
    while left < right:
        if s[left] != s[right]:
            return False
        left += 1
        right -= 1
    return True
```
2. 滑动窗口
```python
def maxSubArrayLen(nums,k):
    n = len(nums)
    if n < k:
        return 0
    window_sum = sum(nums[:k])
    max_sum = window_sum
    for right in range(k,n):
        window_sum = window_sum - nums[right - k] + nums[right]
        max_sum = max(max_sum,window_sum)
    return max_sum
```
3. 接雨水
```python
t = int(input())
for _ in range(t):
    n = int(input())
    height = [int(i) for i in input().split()]
    leftmax = 0
    rightmax = 0
    left = 0
    right = n - 1
    water = 0

    while left <= right:
        if leftmax <= rightmax:
            water += max(leftmax - height[left], 0)
            leftmax = max(leftmax, height[left])
            left += 1
        else:
            water += max(rightmax - height[right], 0)
            rightmax = max(rightmax, height[right])
            right -= 1
    print(water)
```

### 六、单调栈
1.
```python
def next_greater_element(nums):
    n = len(nums)
    res = [-1]*n
    stack = []
    
    for i in range(n-1,-1,-1):
        while stack and nums[stack[-1]] <= nums[i]:
        stack.pop()
        if stack:
            res[i] = nums[stack[-1]]

        stack.append(i)
    return res
```
2. 矩形
```python
def maximalRectangle(self, matrix: List[List[str]]):
    m, n = len(matrix), len(matrix[0])
    heights = [0] * (n + 1)
    maxarea = 0

    for row in matrix:
        for i, val in enumerate(row):
            heights[i] = heights[i] + 1 if val == "1" else 0

        stack = []
        for i, height in enumerate(heights):
            while stack and heights[stack[-1]] > height:
                p = stack.pop()
                width = i if not stack else i - stack[-1] - 1
                maxarea = max(maxarea, heights[p] * width)
            stack.append(i)

    return maxarea
```
3. 接雨水
```python
n = int(input())
height = list(map(int, input().split()))
stack = []
water = 0

for i, h in enumerate(height):
    while stack and height[stack[-1]] < h:
        bottom_idx = stack.pop()
        if not stack:
            break
        left_idx = stack[-1]
        width = i - left_idx - 1
        depth = min(height[left_idx], h) - height[bottom_idx]
        water += width * depth
    stack.append(i)

print(water)
```

### 七、递归
1. 爆栈
```python
import sys
sys.setrecursionlimit(1 << 30)
```
2. 避免重复计算子问题
```python
from functools import lru_cache
@lru_cache(maxsize=None)       
```
3. 回溯
```python
def backtracking(parameters):
    if ... : # 终止条件
        # 存放结果
        return
    for ... : # 选择本层集合中的元素
        # 处理节点
        backtracking(...) # 参数一般会包含做过的选择的信息
        # 撤销处理信息
```

### 八、广度优先搜索 BFS
起点（0，0）到值为1的目标点的最短路径长度（2为障碍）
```python
from collections import deque

def move(x, y, pathlen):
    direls = [(1,0), (0,1), (-1,0), (0,-1)]
    res = []
    for dire in direls:
        tx, ty = x + dire[0], y + dire[1]
        if 0 <= tx < m and 0 <= ty < n and mat[tx][ty]!=2 \
                and (tx, ty) not in searched:
            res.append((tx, ty, pathlen+1))
            searched.add((tx, ty))
    return res

m,n = map(int, input().split())
mat = [[0]*n for _ in range(m)]
searched = set()

for row in range(m):
    mat[row] = list(map(int, input().split()))

route = deque()
route.append(0,0,0)
searched.add((0,0))

while route:
    pos = route.popleft()
    route += move(pos[0], pos[1], pos[2])

    if mat[pos[0]][pos[1]] == 1:
        print(pos[2])
        break
else:
    print("NO")
```

### 九、f-string输出格式
保留x位小数
```python
print(f"{pi:.xf}")
```

### 十、LRU_cache演示使用方法 数的划分
```python
from functools import lru_cache

@lru_cache(maxsize = None)
def partition(n, m = None):
    if m is None:
        m = n
    if n == 0:
        return 1
    if n < 0 or m == 0:
        return 0
    return partition(n - m, m) + partition(n, m - 1)
```

### 十一、快速幂
1. 数值快速幂
```python
def pow_mod(a, b, m):
    r = 1
    while b:
        if b % 2 == 1:
            r = r * a % m
        a = a * a % m
        b = b // 2
    return r % m
2. 矩阵乘法
```python
def mat_mul(A, B, m):
    n = len(A)
    C = [[0]*n for _ in range(n)]
    for i in range(n):
        for j in range(n):
            for k in range(n):
                C[i][j] = (C[i][j] + A[i][k] * B[k][j]) % m
    return C
```
3. 矩阵快速幂 
```python
def mat_pow(A, b, m):
    n = len(A)
    res = [[1 if i == j else 0 for j in range(n)] for i in range(n)]
    while b:
        if b % 2 == 1:
            res = mat_mul(res, A, m)
        A = mat_mul(A, A, m)
        b = b % 2
    return res 
```

### 十二、区间问题
1. 区间合并
```python
def merge_intervals(intervals):
    if not intervals:
        return []
    
    intervals.sort(key = lambda x: x[0])
    merged = [intervals[0]]

    for start, end in intervals[1:]:
        if start <= merged[-1][1]:
            merged[-1][1] = max(merged[-1][1], end)
        else:
            merged.append([start, end])
    
    return merged
```
2. 无重叠区间（移除最少数量的区间使剩余区间互不重叠）
```python
def erase_overlap_intervals(intervals):
    if not intervals:
        return 0
    
    intervals.sort(key = lambda x: x[1])
    count = 0
    end = intervals[0][1]

    for i in range(1, len(intervals)):
        if intervals[i][0] < end:
            count += 1
        else:
            end = intervals[i][1]
    
    return count
```
3. 区间覆盖（选择最少数量的区间覆盖目标区间）
```python
def min_intervals_to_cover(target, intervals):
    intervals.sort(key = lambda x: x[0])
    result = []
    i = 0
    current_end = target[0]

    while i < len(intervals) and current_end < target[1]:
        max_end = current_end
        while i < len(intervals) and intervals[i][0] <= current_end:
            max_end = max(max_end, intervals[i][1])
            i += 1
        
        if max_end == current_end:
            return []
        
        result.append([current_end, max_end])
        current_end = max_end
    
    return result if current_end >= target[1] else []
```
4. 区间点覆盖：右端点排序                                
```python
n = int(input())
a = [int(i) for i in input().split()]
ranges = []
for i, d in enumerate(a):
    ranges.append([i - d, i + d])

ranges = sorted(ranges, key = lambda x: x[0])
right = 0
index = 0
cameras = 0

while right < n:
    cameras += 1
    rightmax = right - 1
    while index < n and ranges[index][0] <= right:
        rightmax = max(ranges[index][1], rightmax)
        index += 1
    right = rightmax + 1

print(cameras)
```

### 十三、区间查询优化（前缀和）
```python
def interval_sum(nums, intervals):
    n = len(nums)
    prefix = [0] * (n + 1)

    for i in range(1, n + 1):
        prefix[i] = prefix[i - 1] + nums[i - 1]
    result = []
    for left, right in intervals:
        result.append(prefix[right+1] - prefix[left])
    return result
```

### 十四、购物：dp+贪心
```python
value, ncoin = map(int, input().split())
coins = [int(i) for i in input().split()]
coins = sorted(coins, reverse=True)
available = 0
cnt = 0

while available < value:
    for coin in coins:
        if available + 1 - coin >= 0:
            cnt += 1
            available += coin
            break

print(cnt)
```

### 十五、candy
```python
# xi+yi 和 xi
n, m = map(int, input().split())
x = []
summ = []
for i in range(n):
    xi, yi = map(int, input().split())
    x.append(xi)
        summ.append(xi + yi)
x = sorted(x)
couple = min(summ)

single = 0
epochs = m // couple * 2

for i in range(n):
    single += x[i]
    epochs = max(epochs, i + 1 + (m - single) // couple * 2)

print(epochs)
```

### 十六、贪心其他排序
1. 最大与最小整数：循环小数排序
```python
n = int(input())
a = [i for i in input().split()]
a = sorted(a, key = lambda x: int(x) / (10 ** len(x) - 1))
print(''.join(a[:-1]), ''.join(a))
# 示例：3/9=0.333...，30/99=0.3030...
```
2. 排队：拓扑排序
```python
n, d = map(int, input().split())
h = []
for i in range(n):
    h.append(int(input()))

result = []
used = [False] * n
while len(result) < n:
    seg = []
    cur_max = -1
    cur_min = 1e10
    for i in range(0, n):
        if used[i]:
            continue
        cur_max = max(cur_max, h[i])
        cur_min = min(cur_min, h[i])
        if cur_max - h[i] <= d and h[i] - cur_min <= d:
            used[i] = True
            seg.append(h[i])
    result = result + sorted(seg)

for j in result:
    print(j)
```

### 十七、Kadane
1. 最大子数组和
```python
def max_subarray_sum(arr):
    max_sum = curr_sum = arr[0]
    for num in arr[1:]:
        curr_sum = max(num, curr_sum + num)
        max_sum = max(max_sum, curr_sum)
    return max_sum
```
2. 最大乘积子数组
```python
def max_product_subarray(nums):
    if not nums:
        return 0
    max_prod = min_prod = result = nums[0]
    for i in range(1, len(nums)):
        if nums[i] < 0:
            max_prod, min_prod = min_prod, max_prod
        max_prod = max(nums[i], max_prod * nums[i])
        min_prod = min(nums[i], min_prod * nums[i])
        result = max(result, max_prod)
    return result
```
3. 返回最大和及子数组起止索引
```python
def max_subarray(arr):
    max_sum = curr_sum = arr[0]
    start = end = 0
    curr_start = 0

    for i in range(1, len(arr)):
        if arr[i] > curr_sum + arr[i]:
            curr_sum = arr[i]
            curr_start = i
        else:
            curr_sum = curr_sum + arr[i]
        
        if curr_sum > max_sum:
            max_sum = curr_sum
            start = curr_start
            end = i
    
    return max_sum, start, end
```

### 十八、Manacher
```python
def longest_palindrome(s):
    if not s:
        return ""
    
    t = "#" + "#".join(s) + "#"
    n = len(t)
    p = [0] * n
    center = right = max_len = start = 0

    for i in range(n):
        if i < right:
            p[i] = min(right - i, p[2 * center - i])
    
        while i - p[i] - 1 >= 0 and i + p[i] + 1 < n and t[i - p[i] - 1] == t[i + p[i] + 1]:
            p[i] += 1
    
        if i + p[i] > right:
            center = i
            right = i + p[i]
    
        if p[i] > max_len:
            max_len = p[i]
            start = (i - max_len) // 2

        return s[start:start + max_len]
```
### 十九、TSP 旅行商
```python
from functools import lru_cache
n = int(input())
cost = [list(map(int, input().split())) for _ in range(n)]
memo = {}
@lru_cache(maxsize=None)
def dfs(mask, visited, current):
    if mask == (1<<n) - 1:
        return cost[current][0] or float('inf')

    res = float('inf')
    for j in range(n):
        if not (mask >> j & 1):
            visited_tuple = tuple(visited)
            if (visited_tuple, current) in memo:
                return memo[(visited_tuple, current)]

            if all(visited): # 指visited里都是True
                if cost[current][0] == 0:
                    return float('inf')
                else:
                    return cost[current][0]
            else:
                min_cost = float('inf')
                for next_city in range(n):
                    if not visited[next_city]:
                        if cost[current][next_city] != 0:
                            new_visited_list = list(visited).copy()
                            new_visited_list[next_city] = True
```

### 二十、动态规划
1. 一维模版
```python
def ap_sequence_template(seq):
    n = len(seq)
    dp = [0]*(n+1)

    dp[0] = 初始值

    for i in range(1, n+1):
        dp[i] = max/min(dp[i-1], 其他状态) + 相关计算

    return dp[n]
```
2. 二维模版
```python
def dp_2d_template(seq1, seq2):
    m, n = len(seq1), len(seq2)
    dp = [[0]*(n+1) for _ in range(m+1)]

    for i in range(m+1):
        dp[i][0] = 初始值
    for j in range(n+1):
        dp[0][j] = 初始值

    for i in range(1, m+1):
        for j in range(1, n+1):
            if 条件:
                dp[i][j] = 转移方程1
            else:
                dp[i][j] = 转移方程2
    return dp[m][n]
```
3. 最长递增子序列 LIS
```python
# O(n^2)
def length_of_LIS(nums):
    if not nums:
        return 0
    n = len(nums)
    dp = [1] * n

    for i in range(n):
        for j in range(i):
            if nums[i] > nums[j]:
                dp[i] = max(dp[i], dp[j] + 1)
    return max(dp)
```

```python
#O(nlogn)贪心+二分
def length_of_LIS_binary(nums):
    tails = []
    for num in nums:
        left, right = 0, len(tails)
        while left < right:
            mid = (left + right) // 2
            if tails[mid] < num:
                left = mid + 1
            else:
                right = mid

        if left == len(tails):
            tails.append(num)
        else:
            tails[left] = num

    return len(tails)
```

```python
#输出最长递增子序列
def print_LIS(nums):
    if not nums:
        return []
        
    n = len(nums)
    dp = [1] * n
    prev = [-1] * n

    for i in range(n):
        for j in range(i):
            if nums[i] > nums[j] and dp[j] + 1 > dp[i]:
                dp[i] = dp[j] + 1
                prev[i] = j
    max_len = max(dp)
    end_idx = dp.index(max_len)
    result = []

    while end_idx != -1:
        result.append(nums[end_idx])
        end_idx = prev[end_idx]

    return result[::-1]
```
4. 最长公共子序列 LCS
```python
#计算长度
def longest_common_subsequence(text1, text2):
    m, n = len(text1), len(text2)
    dp = [[0]*(n+1) for _ in range(m+1)]

    for i in range(1, m+1):
        for j in range(1, n+1):
            if text1[i-1] == text2[j-1]:
                dp[i][j] = dp[i-1][j-1] + 1
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])
```

```python
#重建LCS
def build_lcs():
    i, j = m, n
    lcs = []
    while i > 0 and j > 0:
        if text1[i-1] == text2[j-1]:
            lcs.append(text1[i-1])
            i -= 1
            j -= 1
        elif dp[i-1][j] > dp[i][j-1]:
            i -= 1
        else:
            j -= 1
    return ''.join(reversed(lcs))

return dp[m][n], build_lcs()
```

```python
#空间优化的
def LCS_optimized(text1, text2):
    if len(text1) < len(text2):
        text1, text2 = text2, text1
    m, n = len(text1), len(text2)
    prev = [0] * (n+1)
    curr = [0] * (n+1)

    for i in range(1, m+1):
        for j in range(1, n+1):
            if text1[i-1] == text2[j-1]:
                curr[j] = prev[j-1] + 1
            else:
                curr[j] = max(prev[j], curr[j-1])
        prev, curr = curr, [0] * (n+1)
    return prev[n]
```

4. 最长回文子序列
```python
def longest_palindromic_subsequence(s):
    n = len(s)
    dp = [[0] * n for _ in range(n)]

    # 初始化：单个字符的回文子序列长度为1
    for i in range(n):
        dp[i][i] = 1

    # 按子串长度从小到大计算
    for length in range(2, n+1):
        for i in range(n - length + 1):
            j = i + length - 1
            if s[i] == s[j]:
                dp[i][j] = dp[i+1][j-1] + 2
            else:
                dp[i][j] = max(dp[i+1][j], dp[i][j-1])

    return dp[0][n-1]
```

5. 最长回文子串
```python
def longest_palindromic_substring(s):
    n = len(s)
    if n < 2:
        return s
    dp = [[False] * n for _ in range(n)]
    start, max_len = 0, 1

    for i in range(n):
        dp[i][i] = True
        
    for i in range(n-1):
        if s[i] == s[i+1]:
            dp[i][i+1] = True
            start = i
            max_len = 2

    for length in range(3, n+1):
        for i in range(n - length + 1):
            j = i + length - 1
            if s[i] == s[j] and dp[i+1][j-1]:
                dp[i][j] = True
                start = i
                max_len = length

    return s[start:start + max_len]
```

```python
#中心扩展法求最长回文子串 时间O(n^2) 空间O(1)
def longest_palindromic_substring_center(s):
    def expand_around_center(left, right):
        while left >= 0 and right < len(s) and s[left] == s[right]:
            left -= 1
            right += 1
        return left + 1, right - 1

    start, end = 0, 0
    for i in range(len(s)):
        l1, r1 = expand_around_center(i, i)
        l2, r2 = expand_around_center(i, i+1)

        if r1 - l1 > end - start:
            start, end = l1, r1
        if r2 - l2 > end - start:
            start, end = l2, r2
    return s[start:end+1]
```

6. 最小编辑距离
```python
def edit_distance(word1, word2):
    m, n = len(word1), len(word2)
    dp = [[0]*(n+1) for _ in range(m+1)]

    # 初始化
    for i in range(m+1):
        dp[i][0] = i
    for j in range(n+1):
        dp[0][j] = j

    for i in range(1, m+1):
        for j in range(1, n+1):
            if word1[i-1] == word2[j-1]:
                dp[i][j] = dp[i-1][j-1]
            else:
                dp[i][j] = 1 + min(dp[i-1][j-1], dp[i-1][j], dp[i][j-1])
    return dp[m][n]
```

```python
#带权重
dp[i][0] = i * cost_del
dp[0][j] = j * cost_ins

dp[i][j] = min(
    dp[i-1][j-1] + cost_rep,
    dp[i-1][j] + cost_del,
    dp[i][j-1] + cost_ins
)
```

7. 正则表达式匹配
```python
def is_match_regex(s, p):
    m, n = len(s), len(p)
    dp = [[False] * (n+1) for _ in range(m+1)]
    
    dp[0][0] = True 

    for j in range(1, n+1):
        if p[j-1] == '*':
            dp[0][j] = dp[0][j-2]

   for i in range(1, m+1):
        for j in range(1, n+1):
            if p[j-1] == s[i-1] or p[j-1] == '.':
                dp[i][j] = dp[i-1][j-1]
            elif p[j-1] == '*':
                dp[i][j] = dp[i][j-2]
                if p[j-2] == s[i-1] or p[j-2] == '.':
                    dp[i][j] = dp[i][j] or dp[i-1][j]
    return dp[m][n]
```

7. 打家劫舍
```python
def rob_linear(nums):
    if not nums:
        return 0
        
    n = len(nums)
    if n == 1:
        return nums[0]
    
    dp = [0] * n
    dp[0] = nums[0]
    dp[1] = max(nums[0], nums[1])

    for i in range(2, n):
        dp[i] = max(dp[i-1], dp[i-2] + nums[i])
    
    return dp[n-1]
```

空间优化版
```python
def rob_linear_optimized(nums):
    prev, curr = 0, 0
    for num in nums:
        prev, curr = curr, max(curr, prev + num)
    return curr
```

环形排列
```python
def rob_circular(nums):
    if not nums:
        return 0
    n = len(nums)
    if n == 1:
        return nums[0]
    # 环形问题拆分为两种线性情况：不偷第一家，或不偷最后一家
    return max(rob_linear(nums[:n-1]), rob_linear(nums[1:]))
```


树形排列
```python
def rob_tree(root):
    def dfs(node):
        if not node:
            # 返回 (偷当前节点的最大值, 不偷当前节点的最大值)
            return (0, 0)
        left = dfs(node.left)
        right = dfs(node.right)
        rob_curr = node.val + left[1] + right[1]
        not_rob_curr = max(left) + max(right)
        return (rob_curr, not_rob_curr)
    return max(dfs(root))
```

### 二十一、食物链
```python
class UFS:
    def __init__(self, items=0):
       self.point = [(i, 0) for i in range(items)]
        self.depth = [1 for i in range(items)]

    def union(self, x, y, phase):
        x_root, phase_x = self.find(x)
        y_root, phase_y = self.find(y)
        
        phase = (phase - phase_x + phase_y) % 3
        
        if x_root == y_root:
            if phase != 0:
                return False
            else:
                return True
        
        if self.depth[x_root] > self.depth[y_root]:
            self.point[y_root] = (x_root, (-phase) % 3)
            self.depth[x_root] = max(self.depth[x_root], self.depth[y_root] + 1)
        else:
            self.point[x_root] = (y_root, phase)
            self.depth[y_root] = max(self.depth[y_root], self.depth[x_root] + 1)
        return True

    def find(self, x):
        if self.point[x][0] == x:
            return (x, 0)
        root, phase = self.find(self.point[x][0])
        phase += self.point[x][1]
        phase %= 3
        self.point[x] = (root, phase)
        return (root, phase)
    
    def __str__(self):
        return str(self.point)
    
    n,k = map(int,input().split())
    ufs = UFS(n+1)
    fake = 0
    
    for _ in range(k):
        a,x,y = map(int,input().split())
        if x > n or y > n or not ufs.union(x,y,a-1):
            fake += 1
    
    print(fake)
```