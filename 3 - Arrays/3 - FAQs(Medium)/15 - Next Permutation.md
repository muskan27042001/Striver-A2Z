# 🟡 15 - Next Permutation

### Brute
```
- Generate all permutations in sorted order
- Linear search for your array
- Return next index permutation, if next doesn't exist then return first index permutation
```

---

### Better
```cpp
vector<int> nextPermutation(vector<int> A){
  nextpermutation(A.begin(),A.end());
  return A;
}
```

---

### Optimal
```cpp
void nextPermutation(vector<int>& nums) {
  int index = -1;
  int n = nums.size();
  for(int i = n-2;i>=0;i--){
    if(nums[i] < nums[i+1]){
      index = i;
      break;
    }
  }
  if(index == -1){
    reverse(nums.begin(), nums.end());
    return;
  }
  for(int i=n-1;i>index;i--){
    if(nums[i] > nums[index]){
      swap(nums[i], nums[index]);
      break;
    }
  }
  reverse(nums.begin() + index + 1, nums.end());
}
```
```
TC = O(N)
SC = O(1)
```
```
   index
2    1    5    4    3    0    0

0 < 0 , no
3 < 0 , no
4 < 3 , no
5 < 4 , no
1 < 5 , yes


0 > 1 , no
0 > 1 , no
3 > 1 , yes
swap(1,3)

   index
2    3    5    4    1    0    0

2    3    0    0    1    4    5
```
