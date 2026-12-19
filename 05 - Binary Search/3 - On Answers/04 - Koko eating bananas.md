# 🔴 04 - Koko eating bananas

### Brute
```cpp
bool canFinish(vector<int>& piles, int speed, int h) {
  long long hours = 0;
  for(int pile : piles){
    hours += (pile+speed-1) / speed;
    if (hours > h) {
      return false;
    }
  }
  return hours <= h;
}
 
int minEatingSpeed(vector<int>& piles, int h) {
  int maxPile = *max_element(piles.begin(), piles.end());
  for(int speed=1;speed<=maxPile;speed++){
    if(canFinish(piles, speed, h)){
      return speed;
    }
  }
  return maxPile;
}
```
```
TC = O(N x max(piles))
SC = O(1)
```

---

### Optimal
```cpp
int minimumRateToEatBananas(vector<int> nums, int h) {
  int low = 1;
  int high = *max_element(nums.begin(), nums.end());
  while(low <= high){
    int mid = low + (high-low)/2;
    long long totalH = calculate(nums, mid);
    if(totalH > h){
      low = mid + 1;
    }
    else{
      high = mid - 1;
    }
  }
  return low;
}

long long calculate(vector<int> nums, int hours){
  long long totalH = 0;
  int n = nums.size();
  for(int i=0;i<n;i++){
    totalH += ceil((double)nums[i] / (double)hours);
  }
  return totalH;
}
```
```
TC = O(Nlog(maxElement))
SC = O(1)
```
```
n = 4 , nums = [7, 15, 6, 3] , h = 8

low = 1 , high = 15
mid = 8
totalH = calculate(nums, 8)
1 + 2 + 1 + 1 = 5 <= h
high = mid -1

low = 1 , high = 7
mid = 4
totalH = calculate(nums, 4)
2 + 4 + 2 + 1 = 9 > h
low = mid + 1

low = 5 , high = 7
mid = 6
2 + 3 + 1 + 1 = 7 <= h
high = mid - 1

low = 5 , high = 6
mid = 5
2 + 3 + 2 + 1 = 8 <= h
high = mid - 1

low = 5 , high = 5
mid = 5
2 + 3 + 2 + 1 = 8 <= h
high = mid - 1


low = 5 , high = 4

return low = 5
```
