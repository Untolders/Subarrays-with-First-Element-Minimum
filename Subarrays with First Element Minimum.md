You are given an integer array arr[ ]. Your task is to count the number of subarrays where the first element is the minimum element of that subarray.

Note: A subarray is valid if its first element is not greater than any other element in that subarray.

Examples:
```
Input: arr[] = [1, 2, 1]
Output: 5
Explanation:
All possible subarrays are:
[1], [1, 2], [1, 2, 1], [2], [2, 1], [1]
Valid subarrays are:
[1], [1, 2], [1, 2, 1], [2], [1] -> total 5
```
```
Input: arr[] = [1, 3, 5, 2]
Output: 8
Explanation:
Valid subarrays are: [1], [1, 3], [1, 3, 5], [1, 3, 5, 2], [3], [3, 5], [5], [2] -> total 8
```
Constraints:
1 ≤ arr.size() ≤ 5*104
1 ≤ arr[i] ≤ 105

```cpp
class Solution {
  public:
    int countSubarrays(vector<int> &arr) {
       int n=arr.size();

        stack<int> st;

        int res=0;

        for(int i=n-1;i>=0;i--){

            while(!st.empty() && arr[st.top()]>=arr[i]) st.pop();

            int next=st.empty()?n:st.top();

            res+=(next-i);

            st.push(i);

        }

        return res;
    }
};
```
