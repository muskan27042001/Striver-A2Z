# 🟢 03 - Second Largest Element

### Brute
```cpp   
int secondLargest(vector<int>& nums) {
  int n = nums.size();
  if(n < 2){
    return -1;
  }
  vector<int> sortedNums = nums;
  sort(sortedNums.begin(), sortedNums.end());
  int largest = sortedNums[n - 1];
  for(int i=n-2;i>=0;i--){
    if(sortedNums[i] < largest) {
      return sortedNums[i];
    }
  }
  return -1;
}
```
```
TC = O(NlogN)
SC = O(N)
```

---

### Better
```cpp
int secondLargest(vector<int>& nums) {
  int n = nums.size();
  if(n < 2){
    return -1;
  }
  int largest = nums[0];
  for(int i=1;i<n;i++){
    if(nums[i] > largest){
      largest = nums[i];
    }
  }
  int secondLargest = 0;
  bool hasSecond = false;
  for(int num : nums){
    if(num < largest){
      if(!hasSecond || num > secondLargest){
        secondLargest = num;
        hasSecond = true;
      }
    }
  }
  if(!hasSecond){
    return -1;
  }
  return secondLargest;
}
```
```
TC = O(N)
SC = O(1)
```

---

### Optimal
```cpp
int secondLargestElement(vector<int>& nums) {
  int largest = nums[0];
  int sLargest = INT_MIN;
  for(int i=0;i<nums.size();i++){
    if(nums[i] > largest){
      sLargest = largest;
      largest = nums[i];
    }
    else if(nums[i] > sLargest && nums[i] < largest){
      sLargest = nums[i];
    }
  }
  return sLargest == INT_MIN ? -1 : sLargest;
}
```
```
TC = O(N)
SC = O(1)
```
```
1  2  4  7  7  5  
largest = 1
sLargest = INT_MIN

2 > largest , yes
largest = 2
sLargest = 1

4 > largest , yes
largest = 4
sLargest = 2

7 > largest , yes
largest = 7
sLargest = 4

7 > largest , no
largest = 7
sLargest = 4

5 > largest , no
largest = 7
sLargest = 4
```
