# 🟡 01 - Majority Element-1

### Brute
```cpp
int majorityElement(vector<int>& nums) {
  int n = nums.size();
  for(int i=0;i<n;i++){
    int cnt = 0;
    for(int j=0;j<n;j++){
      if(nums[i] == nums[j]){
        cnt++;
      }
    }
    if(cnt > n/2){
       return nums[i];
    }
  }
  return -1;
}
```
```
TC = O(N^N)
SC = O(1)
```

---

### Better
```cpp
int majorityElement(vector<int>& nums) {
  int n = nums.size();
  unordered_map<int,int> mpp;
  for(int i=0;i<n;i++){
    mpp[nums[i]]++;
  }
  for(auto it : mpp){
    if(it.second > n/2){
      return it.first;
    }
  }
  return -1;
}
```
```
TC = O(NlogN) + O(N)
SC = O(N)
```

 ---
 
### Optimal - MOORE'S VOTING ALGORITHM
```cpp
int majorityElement(vector<int>& nums) {
  int n = nums.size();
  int cnt = 0;
  int el = 0;
  for(int i=0;i<n;i++){
    if(cnt == 0){
      cnt = 1;
      el = nums[i];
    }
    else if(nums[i] == el){
      cnt++;
    }
    else{
      cnt--;
    }
  }
  int cnt1 = 0;
  for(int i=0;i<n;i++){
    if(nums[i] == el){
      cnt1++;
    }
  }
  if(cnt1 > n/2){
    return el;
  }
  return -1;
}
```
```
TC = O(N)
SC = O(1)
```
```
7  7  5  7  5  1  5  7  5  5  7  7  5  5  5  5
0  1  2  3  4  5  6  7  8  9  10 11 12 13 14 15
cnt = 0

i = 0
el = 7
cnt = 1

i = 1
cnt = 2

i = 2
cnt = 1

i = 3
cnt = 2

i = 4
cnt = 1

i = 5
cnt = 0

i = 6
el = 5
cnt = 1

i = 7
cnt = 0

i = 8
el = 5
cnt = 1

i = 9
cnt = 2

i = 10
cnt = 1

i = 11
cnt = 0

i = 12
el = 5
cnt = 1

i = 13
cnt = 2

i = 14
cnt = 3

i = 15
cnt = 4

el = 5
cnt1 = 9 > 15/2 , true
```
