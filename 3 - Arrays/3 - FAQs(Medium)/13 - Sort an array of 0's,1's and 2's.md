# 🟡 13 - Sort an array of 0's,1's and 2's

### Brute
```cpp
void sortZeroOneTwo(vector<int>& arr) {
  int n = arr.size();
  int cnt0 = 0;
  int cnt1 = 0;
  int cnt2 = 0;
  for(int i=0;i<n;i++){
    if(arr[i] == 0){
      cnt0++;
    }
    else if(arr[i] == 1){
      cnt1++;
    }
    else{
      cnt2++;
    }
  }
  for(int i=0;i<cnt0;i++){
    arr[i] = 0;
  }
  for(int i=cnt0;i<cnt0+cnt1;i++){
    arr[i] = 1;
  }
  for(int i=cnt0+cnt1;i<n;i++){
    arr[i] = 2;
  }
}
```
```
TC = O(2N)
SC = O(1)
```

---

### Optimal - DUTCH NATIONAL FLAG ALGORITHM (DNF)
```cpp
void sortZeroOneTwo(vector<int>& nums) {
  int n = nums.size();
  int l = 0;
  int m = 0;
  int h = n - 1;
  while(m <= h){
    if(nums[m] == 0){
      swap(nums[l], nums[m]);
      l++;
      m++;
    }
    else if(nums[m] == 1){
      m++;
    }
    else{
      swap(nums[m], nums[h]);
      h--;
    }
  }
}
```
```
TC = O(N)
SC = O(1)
```
```
[ 2 , 0 , 2 , 1 , 1 , 0 ]
 l,m                  h
arr[mid] == 2 

[ 0 , 0 , 2 , 1 , 1 , 2 ]
 l,m              h
arr[mid] == 0

[ 0 , 0 , 2 , 1 , 1 , 2 ]
     l,m          h
arr[mid] == 0

[ 0 , 0 , 2 , 1 , 1 , 2 ]
         l,m      h
arr[mid] == 2

[ 0 , 0 , 1 , 1 , 2 , 2 ]
         l,m  h
arr[mid] == 1

[ 0 , 0 , 1 , 1 , 2 , 2 ]
          l  m,h
arr[mid] == 1

[ 0 , 0 , 1 , 1 , 2 , 2 ]
          l   h   m
```
