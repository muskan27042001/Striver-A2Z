# 🟢 02 - Largest Element

### Brute
```cpp
int largestElement(const vector<int>& nums) {
  vector<int> sortedNums = nums;
  sort(sortedNums.begin(), sortedNums.end());
  return sortedNums.back();
}
```
```
TC = O(NlogN)
SC = O(N)
```

---

### Optimal
```cp
int largestElement(vector<int>& nums) {
  int largest = INT_MIN;
  for(int i=0;i<nums.size();i++){
    if(nums[i] > largest){
      largest = nums[i];
    }
  }
  return largest;
}
```
```
TC = O(N)
SC = O(1)
```
```
1    4    7    3    9
largest = 1
4>1 , yes , largest = 4
7>4 , yes , largest = 7
3>7 , no
9>7 , yes , largest = 9
```
