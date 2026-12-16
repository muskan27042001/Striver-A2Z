# 🟡 02 - Floor and ceil in sorted array

```cpp
vector<int> getFloorAndCeil(vector<int> nums, int x) {
  vector<int> ans;
  int fl = floor(nums, x);
  int ce = ceil(nums, x);
  ans.push_back(fl);
  ans.push_back(ce);
  return ans;
}

// Largest number in array <= target
int floor(vector<int>& nums, int x){
  int fl = -1;
  int n = nums.size();
  int l = 0;
  int h = n-1;
  while(l <= h){
    int mid = l + (h-l)/2;
    if(nums[mid] <= x){
      fl = nums[mid];
      l = mid + 1;
    }
    else{
      h = mid - 1;
    }
  }
  return fl;
}

// Smallest number in array >= target
int ceil(vector<int>& nums, int x){
  int ce = -1;
  int n = nums.size();
  int l = 0;
  int h = n-1;
  while(l <= h){
    int mid = l + (h-l)/2;
    if(nums[mid] >= x){
      ce = nums[mid];
      h = mid - 1;
    }
    else{
      l = mid + 1;
    }
  }
  return ce;
}
```
```
TC = O(logN)
SC = O(1)
```
