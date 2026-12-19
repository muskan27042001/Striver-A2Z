# 🟡 09 - Count occurrences in a sorted array

### Brute
```cpp
int countOccurrence(vector<int>& arr, int target) {
  int count = 0;
  for(int i=0;i<(int)arr.size();i++){
    if(arr[i] == target){
      count++;
    }
  }
  return count;
}
```
```
TC = O(N)
SC = O(1)
```

---

### Optimal
```cpp
int countOccurrences(vector<int>& arr, int target) {
  int ans;
  int first = firstOccurence(arr, target);
  if(first == -1){
    return 0;
  }
  int last = lastOccurence(arr, target);
  return last - first + 1;
}

int firstOccurence(vector<int>& nums, int target){
  int first = -1;
  int n = nums.size();
  int l = 0;
  int h = n-1;
  while(l <= h){
    int mid = l + (h-l)/2;
    if(nums[mid] == target){
      first = mid;
      h = mid - 1;
    }
    else if(nums[mid] < target){
      l = mid + 1;
    }
    else{
      h = mid - 1;
    }
  }
  return first;
}

int lastOccurence(vector<int>& nums, int target){
  int last = -1;
  int n = nums.size();
  int l = 0;
  int h = n-1;
  while(l <= h){
    int mid = l + (h-l)/2;
    if(nums[mid] == target){
      last = mid;
      l = mid + 1;
    }
    else if(nums[mid] < target){
      l = mid + 1;
    }
    else{
      h = mid - 1;
    }
  }
  return last;
}
```
```
TC = O(logN)
SC = O(1)
```
```
[0, 0, 1, 1, 1, 2, 3], target = 1
 0  1  2  3  4  5  6

first = 2
last = 4
count = 4-2+1 = 3
```
