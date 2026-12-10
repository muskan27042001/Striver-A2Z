# 🟡 Rearrange array elements by sign

### Brute
```cpp
vector<int> rearrangeArray(vector<int>& nums) {
  int n = nums.size();
  vector<int> pos;
  vector<int> neg;
  for(int i=0;i<n;i++){
    if(nums[i] >= 0){
      pos.push_back(nums[i]);
    }
    else{
      neg.push_back(nums[i]);
    }
  }
  for(int i=0;i<n/2;i++){
    nums[2*i] = pos[i];
    nums[2*i + 1] = neg[i];
  }
  return nums;
}
```
```
TC = O(N)
SC = O(N)
```

---

### Optimal
```cpp
vector<int> rearrangeArray(vector<int>& nums) {
  int n = nums.size();
  vector<int> ans(n, 0);
  int posIndex = 0;
  int negIndex = 1;
  for(int i=0;i<n;i++){
    if(nums[i] < 0){
      ans[negIndex] = nums[i];
      negIndex += 2;
    }
    else{
      ans[posIndex] = nums[i];
      posIndex += 2;
    }
  } 
  return ans;
}
```
```
TC = O(N)
SC = O(N)
```
```
A[] =   3  1  -2  -5  2  -4
        0  1   2   3  4   5 = index

i = 0 (3)
posIndex = 0
negIndex = 1
ans =   3  
        0  1   2   3  4   5 = index

i = 1(1)
posIndex = 2
negIndex = 1
ans =   3      1
        0  1   2   3  4   5 = index

i = -2(2)
posIndex = 4
negIndex = 1
ans =   3  -2  1
        0  1   2   3  4   5 = index

i = -5(3)
posIndex = 4
negIndex = 3
ans =   3  -2  1  -5
        0  1   2   3  4   5 = index

i = 2(4)
posIndex = 4
negIndex = 5
ans =   3  -2  1  -5  2
        0  1   2   3  4   5 = index

i = -4(5)
posIndex = 6
negIndex = 5
ans =   3  -2  1  -5  2  -4
        0  1   2   3  4   5 = index

ans = [3  -2  1  -5  2  -4]
```
