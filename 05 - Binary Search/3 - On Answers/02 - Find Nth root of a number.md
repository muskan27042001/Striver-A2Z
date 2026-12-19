# 🟡 02 - Find Nth root of a number

### Brute
```cpp
int comparePower(long long base, int power, long long limit) {
  long long result = 1;
  for(int i=0;i<power;i++){
    result *= base;
    if(result > limit){
      return 1;
    }
  }
  if(result == limit){
    return 0;
  }
  return -1;
}

int nthRoot(int n, int m) {
  for(int base=0;base<=m;base++){
    int comparison = comparePower(base, n, m);
    if(comparison == 0){
      return base;
    }
    if(comparison > 0){
      break;
    }
  }
  return -1;
}
```
```
TC = O(N*M)
SC = O(1)
```

---

### Optimal
```cpp
int NthRoot(int N, int M) {
  int l = 1;
  int h = M;
  while(l <= h){
    int mid = l + (h-l)/2;
    int midN = solve(N, M, mid);
    if(midN == 1){
      return mid;
    }
    else if(midN == 0){
      l = mid + 1;
    }
    else{
      h = mid - 1;
    }
  }
  return -1;
}

int solve(int N, int M, int mid){
  long long ans = 1;
  for(int i=0;i<N;i++){
    ans = ans*mid;
    if(ans > M){
      return 2;
    }
  }
  if(ans == M){
    return 1;
  }
  return 0;
}
```
```
TC = O(logN)
SC = O(1)
```
```
N = 3 , M = 27

l = 1 , h = 27
mid = 14
midN = solve(3,27,14)
ans = 1
ans = 14
ans = 14*14 > M
return 2
h = 13

l = 1 , h = 13
mid = 7
midN = solve(3,27,7)
ans = 1
ans = 7
ans = 7*7 > M
return 2
h = 6

l = 1 , h = 6
mid = 4
midN = solve(3,27,4)
ans = 1
ans = 4
ans = 4*4
ans = 4*4*4 > M
return 2
h = 3

l = 1 , h = 3
mid = 2
midN 
solve(3,27,2)
ans = 1
ans = 2
ans = 2*2
ans = 2*2*2 < mid
return 0
l = 3

l = 3, h = 3
mid = 3
midN = solve(3,27,3)
ans = 1
ans = 3
ans = 3*3
ans = 3*3*3 == M
return 1
return mid = 3
```
