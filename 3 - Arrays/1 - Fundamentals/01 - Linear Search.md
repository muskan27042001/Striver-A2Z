# 🟢 01 - Linear search

```cpp
int linearSearch(vector<int>& nums, int target) {
  for(int i=0;i<nums.size();i++){
    if(nums[i] == target){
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
```
6  7  8  4  1 , num = 4
i = 0 : 6 == 4 , no
i = 1 : 7 == 4 , no
i = 2 : 8 == 4 , no
i = 3 : 4 == 4 , yes , return 3
```
