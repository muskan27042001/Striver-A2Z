# 🟡 02 - Lower Bound

### Lower Bound - Smallest index such that arr[index] >= target

### Brute 
```cpp
int lowerBound(vector<int>& arr, int x) {
  for(int i=0;i<(int)arr.size();i++){
    if(arr[i] >= x){
      return i;
    }
  }
  return (int)arr.size();
}
```
```
TC = O(N)
SC = O(1)
```

---

### Optimal
```cpp
int lowerBound(vector<int> &nums, int x){
  int n = nums.size();
  int l = 0;
  int h = n-1;
  int ans = n;
  while(l <= h){
    int mid = l + (h-l)/2;
    if(nums[mid] >= x){
      ans = mid;
      h = mid - 1;
    }
    else{
      l = mid + 1;
    }
  }
  return ans;
}
```
```
TC = O(logN)
SC = O(1)
```
```
arr[] = [2, 3, 7, 10, 11, 11, 25], target = 9


arr[] = [2, 3, 7, 10, 11, 11, 25]
         l         m           h
arr[m] = 10 > target , ans = m = 3 , h = m-1;


arr[] = [2, 3, 7, 10, 11, 11, 25]
         l  m  h
arr[m] = 3 < target , l = m + 1


arr[] = [2, 3,   7  , 10, 11, 11, 25]
               l,m,h 
arr[m] = 7 < target , l = m + 1
```
