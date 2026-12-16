# 🟡 03 - First and last occurrence

```cpp
vector<int> searchRange(vector<int> &nums, int target) {
  vector<int> ans;
  int first = firstOccurence(nums, target);
  int last = lastOccurence(nums, target);
  ans.push_back(first);
  ans.push_back(last);
  return ans;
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
nums = [5,7,7,8,8,10]
target = 8

Finding First Occurrence
low = 0
high = 5
mid = 2
nums[2] = 7 < 8

low = 3
high = 5
mid = 4
nums[4] = 8
first = 4

low = 3
high = 3
mid = 3
nums[3] = 8
first = 3
First Occurrence = 3

Finding Last Occurrence
low = 0
high = 5
mid = 2
nums[2] = 7 < 8

low = 3
high = 5
mid = 4
nums[4] = 8
last = 4

low = 5
high = 5
mid = 5
nums[5] = 10 > 8

high = 4

Last Occurrence = 4
Answer = {3,4}
```
