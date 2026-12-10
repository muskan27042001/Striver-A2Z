# 🟢 Two sum

### Brute
```cpp
vector<int> twoSum(vector<int>& nums, int target) {
  int n = nums.size();
  for(int i=0;i<n;i++){
    for(int j=0;j<n;j++){
      if(i == j){
        continue;
      }
      if(nums[i] + nums[j] == target){
        return {i,j};
      }
    }
  }
  return {};
}
```
```
TC = o(N^N)
SC = O(1)
```

---

### Better
```cpp
vector<int> twoSum(vector<int>& nums, int target) {
  int n = nums.size();
  unordered_map<int,int> mpp;
  for(int i=0;i<n;i++){
    int more = target - nums[i];
    if(mpp.find(more) != mpp.end()){
      return {mpp[more],i};
    }
    mpp[nums[i]] = i;
  }
  return {};
}
```
```
TC = O(NlogN)
SC = O(N)
```

---

### Optimal
```cpp
bool twoSum(vector<int>& nums, int target) {
  int n = nums.size();
  sort(nums.begin(), nums.end());
  int l = 0;
  int r = n - 1;
  while(l < r){
    int sum = nums[l] + nums[r];
      if(sum == target){
        return true;
      }
      else if(sum < target){
        l++;
      }
      else{
        r--;
      }
    }
    return false;  
}
```
```    
TC = O(NlogN) + O(N)
SC = O(1)
```
```
0 , -1 , 2 , -3 , 1  , target = -2

-3 , -1 , 0 , 1 , 2
l                 r

sum = -3 + 2 = -1 > target

-3 , -1 , 0 , 1 , 2
l             r

sum = -3 + 1 = -2 == target
return true
```
