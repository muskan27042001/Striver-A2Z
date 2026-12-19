# 🟡 03 - Find the smallest divisor

### Brute
```cpp
bool isSumSmallEnough(vector<int>& nums, int divisor, int threshold) {
  int total = 0;
  for(int num : nums){
    total += (num + divisor - 1) / divisor;
    if(total > threshold){
      return false;
    }
  }
  return total <= threshold;
}

int smallestDivisor(vector<int>& nums, int threshold) {
  int maxValue = *max_element(nums.begin(), nums.end());
  for(int divisor=1;divisor<=maxValue;divisor++){
    if(isSumSmallEnough(nums, divisor, threshold)){
      return divisor;
    }
  }
  return maxValue;
}
```
```
TC = O(N x max(nums))
SC = O(1)
```

---

### Optimal
```cpp
int smallestDivisor(vector<int> &nums, int limit) {
  int l = 1;
  int h = *max_element(nums.begin(), nums.end());
  while(l <= h){
    int mid = l + (h - l)/2;
    if(sumByD(nums, mid) <= limit){
      h = mid - 1;
    }
    else{
      l = mid + 1;
    }
  }
  return l;
}

long long sumByD(vector<int> nums, int div){
  int n = nums.size();
  long long sum = 0;
  for(int i=0;i<n;i++){
    sum += ceil((double)nums[i] / (double)div);
  }
  return sum;
}
```
```
TC = O(Nlog(maxElement))
SC = O(1)
```
```
nums = [1, 2, 3, 4, 5], limit = 8

l = 1 , h = 5
mid = 3
sumByD(nums,3)
1 + 1 + 1 + 2 + 2 = 7 <= limit
h = mid - 1

l = 1 , h = 2
mid = 1
sumByD(nums,1)
1 + 2 + 3 + 4 + 5 = 15 > limit
l = mid + 1

l = 2 , h = 2
mid = 2
sumByD(nums,2)
1 + 1 + 2 + 2 + 3 = 9 > limit
l = mid + 1

l = 3 , h = 2
return l = 3
```
