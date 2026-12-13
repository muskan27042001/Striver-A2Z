# 🟡 01 - Majority Element-II

### Brute
```cpp
vector<int> majorityElementTwo(vector<int>& nums) {
  int n = nums.size();
  vector<int> ans;
  for(int i=0;i<n;i++){
    int cnt = 0;
    for(int j=0;j<n;j++){
      if(nums[j] == nums[i]){
         cnt++;
      }
    }
    bool notAdded = find(ans.begin(), ans.end(), nums[i]) == ans.end();
    if(cnt > n/3 && notAdded){
      ans.push_back(nums[i]);
    }
    if(ans.size() == 2){
      break;
    }
  }
  return ans;
}
```
```
TC = O(N^N)
SC = O(1)
```

---

### Better
```cpp    
vector<int> majorityElement(vector<int>& nums) {
  int threshold = nums.size() / 3;
  map<int, int> mpp;
  vector<int> ans;
  for(int it : nums) {
    mpp[it]++;
  }
  for(const auto& it : mpp) {
    if (it.second > threshold) {
      ans.push_back(it.first);
    }
    if (ans.size() == 2) {
      break;
    }
  }
  return ans;
}
```
```
TC = O(NlogN)
SC = O(N)
```

---

## Optimal
```cpp
vector<int> majorityElementTwo(vector<int>& nums) {
  int el1 = nums[0];
  int el2 = nums[0];
  int cnt1 = 0;
  int cnt2 = 0;
  for(int it : nums){
    if(it == el1){
      cnt1++;
    }
    else if(it == el2){
      cnt2++;
    }
    else if(cnt1 == 0){
      el1 = it;
      cnt1 = 1;
    }
    else if(cnt2 == 0){
      el2 = it;
      cnt2 = 1;
    }
    else {
      cnt1--;
      cnt2--;
    }
  }
  int count1 = 0;
  int count2 = 0;
  for(int it : nums){
    if(it == el1){
      count1++;
    }
    else if(it == el2){
      count2++;
    }
  }
  int threshold = nums.size() / 3;
  vector<int> ans;
  if(count1 > threshold) {
    ans.push_back(el1);
  }
  if (el2 != el1 && count2 > threshold) {
    answer.push_back(el2);
  }
  return ans;
}
```
```
TC = O(N)
SC = O(1)
```
```
nums = [1, 2, 1, 1, 3, 2, 2]

cnt1 = 0
cnt2 = 0

i = 0 (1)
cnt1 = 1 , el1 = 1

i = 1 (2)
cnt1 = 1 , el1 = 1
cnt2 = 1 , el2 = 2

i = 2 (1)
cnt1 = 2 , el1 = 1
cnt2 = 1 , el2 = 2

i = 3 (1)
cnt1 = 3 , el1 = 1
cnt2 = 1 , el2 = 2

i = 4 (3)
cnt1 = 2 , el1 = 1
cnt2 = 0 , el2 = 2

i = 5 (2)
cnt1 = 2 , el1 = 1
cnt2 = 1 , el2 = 2

i = 6 (2)
cnt1 = 2 , el1 = 1
cnt2 = 2 , el2 = 2

nums = [1, 2, 1, 1, 3, 2, 2]
i = 0 , count1 = 1, count2 = 0
i = 1 , count1 = 1, count2 = 1
i = 2 , count1 = 2, count2 = 1
i = 3 , count1 = 3, count2 = 1
i = 4 , count1 = 1, count2 = 1
i = 5 , count1 = 3, count2 = 2
i = 6 , count1 = 3, count2 = 3
```
