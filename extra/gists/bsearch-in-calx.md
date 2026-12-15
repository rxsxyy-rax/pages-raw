# freebuttpics

[home](/) [blog](/blog/) [projects](/projects) [socials](/socials) [extra](/extra/)

---

# bsearch in calx

```
fn bsearch(ls: List&lti32>, n: i32) {
    var lo: usize = 0
    var hi: usize = ls.len()
    var i: i32 = 0
    while lo < hi {
        let m = (lo + hi) / 2
        if ls[m] < n {
            lo = m + 1
        } else {
            hi = m
        }
        i += 1
    }
    if lo < ls.len() and ls[lo] == n {
        println("{n}: found at index {lo} in {i} steps")
    } else {
        println("{n}: not found ({i} steps)")
    }
}

fn main() {
    let ls: List&lti32> = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20]
    bsearch(ls, 10)
    bsearch(ls, 2)
    bsearch(ls, 17)
}
```

<button class="copy" onclick="navigator.clipboard.writeText(document.querySelector('pre code, pre').innerText)">copy code</button>

---
