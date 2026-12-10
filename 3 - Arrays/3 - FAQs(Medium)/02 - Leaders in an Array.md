# 🟡 Leaders in an Array

### Brute
```cpp
vector<int> leaders(vector<int>& nums) {
  int n = nums.size();
  for(int i=0;i<n;i++){
    bool leader = true;
    for(int j = i+1;j<n;j++){
      if(nums[j] > nums[i]){
        leader = false;
        break;
      }
    }
    if(leader == true){
      ans.push_back(nums[i]);
    }
  }
  return ans;
}
```
```
TC = O(N^N)
SC = O(1)
```

---

### Optimal
```cpp
vector<int> leaders(vector<int>& nums) {
  int n = nums.size();
  int maxi = INT_MIN;
  vector<int> ans;
  for(int i=n-1;i>=0;i--){
    if(nums[i] > maxi){
      ans.push_back(nums[i]);
    }
    maxi = max(maxi, nums[i]);
  }
  sort(ans.begin(), ans.end());
  return ans;
}
```    
```
TC = O(NlogN)
SC = O(1)
```
```
10  22  12  3  0  6
5   4   3   2  1  0 = index

maxi = INT_MIN  

i = 0
6 > INT_MIN , true
ans = 6 , maxi = 6

i = 1
0 > 6 , no
ans = 6 , maxi = 6

i = 2
3 > 6 , no
ans = 6 , maxi = 6

i = 3
12 > 6 , true
ans = 6 , 12 , maxi = 12

i = 4
22 > 12 , true
ans = 6 , 12 , 22 , maxi = 22

i = 5
10 > 22 , no
ans =  6 , 12 , 22 , maxi = 22

ans = 22 , 12 , 6
```
