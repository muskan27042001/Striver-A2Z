# 🟢 01 - Search in sorted array

### Brute
```cpp
int search(vector<int> &nums, int target){
  int n = arr.size();
  for(int i=0;i<n;i++){
    if(arr[i] == x){
      return i;
    }
  }
  return -1;
}
```
```
TC = O(N)
SC = O(1)
```

---

### Optimal
```cpp
int search(vector<int> &nums, int target){
  int n = nums.size();
  int l = 0;
  int h = n-1;
  while(l <= h){
    int mid = l + (h-l)/2;
    if(nums[mid] == target){
      return mid;
    }
    else if(nums[mid] < target){
      l = mid + 1;
    }
    else{
      h = mid - 1;
    }
  }
  return -1;
}
```
```
TC = O(logN)
SC = O(1)
```
```
arr = [2, 4, 6, 8, 10, 12, 14]
K = 10

low = 0
high = 6
mid = (0 + 6) / 2 = 3
arr[3] = 8 < 10

low = 4
high = 6
mid = (4 + 6) / 2 = 5
arr[5] = 12 > 10

low = 4
high = 4
mid = (4 + 4) / 2 = 4
arr[4] = 10
arr[mid] == K

Return 4
```
