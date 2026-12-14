# freebuttpics

[home](/) [blog](/blog/) [projects](/projects) [socials](/socials) [extra](/extra/)

---

# bsearch in calx

```
/// Perform binary search on list 
fn bsearch(ls: List&lt;i32>, n: i32) -> i32 {
    var lo: usize = 0
    var hi: usize = ls.len()
    while lo < hi {
        let m = (lo + hi) / 2
        if ls[m] < n {
            lo = m + 1
        } else {
            hi = m
        }
    }
    if lo < ls.len() and ls[lo] == n {
        return i32.wrap(lo)
    }
    return -1
}

/// Entry point
fn main() {
    let ls: List&lt;i32> = [10, 21, 32, 43, 54, 65, 76, 87, 98, 109, 110, 121]
    println("{bsearch(ls, 10)}")
    println("{bsearch(ls, 87)}")
    println("{bsearch(ls, 54)}")
    println("{bsearch(ls, 121)}")
}
```

<button class="copy" onclick="navigator.clipboard.writeText(document.querySelector('pre code, pre').innerText)">copy code</button>

---
