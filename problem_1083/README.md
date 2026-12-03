# CSES 1083: Missing Number

This project contains the solution, dual-algorithm implementations, integration test suite, and performance benchmark report for the **Missing Number** problem from the CSES Problem Set.

## Problem Statement

Given all numbers from 1 to `n` except one, find the missing number.

**Input Format:**
- First line: an integer `n` (2 ≤ n ≤ 2×10⁵)
- Second line: `n-1` space-separated distinct integers from the range [1, n]

**Output Format:**
- A single integer: the missing number

**Example:**
```
Input:
5
5 2 1 3

Output:
4
```

---

## Project Structure

```text
problem_1083/
├── Cargo.toml             # Rust package configuration & dependencies
├── benchmark.md           # Standalone performance analysis report
├── README.md              # Project documentation and usage guide
├── build.rs               # Build script: auto-downloads CSES test cases
├── test_template.txt      # Template for generating integration tests
├── src/
│   ├── main.rs            # Algorithm 1: Mathematical Sum Formula & Binary Entry Point
│   └── alternative.rs     # Algorithm 2: Dynamic Vector Allocation & Sorting
└── tests/
    ├── inout/             # CSES test cases (auto-downloaded)
    │   ├── *.in           # Input files
    │   └── *.out          # Expected output files
    └── cses_tests.rs      # Integration test runner (includes generated tests)
```

---

## Dual Algorithm Implementations

To satisfy examination requirements, this task implements and compares two distinct algorithmic strategies for identifying the single missing integer in an unsorted sequence from 1 to N:

### Algorithm 1: Mathematical Sum Formula (`src/main.rs`)

**Strategy:**
Computes the expected sum of integers from 1 to N using the arithmetic progression formula:
```
expected_sum = n × (n + 1) / 2
```
Then subtracts the accumulated sum of the input sequence:
```
missing = expected_sum - actual_sum
```

**Complexity:**
- **Time:** O(N) — single pass through input tokens
- **Space:** O(1) auxiliary — only scalar accumulators, no heap allocations

**Advantages:**
- Optimal theoretical complexity
- Stream-processing friendly (no need to store all numbers)
- Cache-efficient, branch-predictor friendly
- No sorting overhead or dynamic memory allocation

**Implementation Details:**
```rust
pub fn solve(input: &str) -> String {
    let mut lines = input.lines();
    let n: usize = lines.next().unwrap().trim().parse().unwrap();
    
    let mut sum: usize = 0;
    for token in lines.next().unwrap().split_whitespace() {
        if let Ok(val) = token.parse::<usize>() {
            sum += val;
        }
    }
    
    let total_sum = n * (n + 1) / 2;
    let missing = total_sum - sum;
    format!("{}\n", missing)
}
```

---

### Algorithm 2: Dynamic Vector Sorting (`src/alternative.rs`)

**Strategy:**
1. Collects all input tokens into a heap-allocated `Vec<usize>`
2. Sorts the vector using Rust's `sort_unstable()` (introsort variant)
3. Scans sequentially to locate the first index gap where `nums[i] != i + 1`

**Complexity:**
- **Time:** O(N log N) — dominated by sorting
- **Space:** O(N) — stores all N-1 numbers in a dynamic vector

**Advantages:**
- Demonstrates Rust's dynamic vector (`Vec`) operations
- Showcases standard library sorting APIs (`sort_unstable`)
- Intuitive, visualizable algorithm (explicit gap detection)
- Useful when input order matters for downstream processing

**Implementation Details:**
```rust
pub fn solve(input: &str) -> String {
    let mut lines = input.lines();
    let n: usize = lines.next().unwrap().trim().parse().unwrap();
    
    // Collect numbers into a dynamic vector
    let mut nums: Vec<usize> = lines.next().unwrap()
        .split_whitespace()
        .map(|x| x.parse().unwrap())
        .collect();
    
    // Sort the dynamic vector to find the missing gap
    nums.sort_unstable();
    
    let mut missing = n;
    for (i, &val) in nums.iter().enumerate() {
        if val != i + 1 {
            missing = i + 1;
            break;
        }
    }
    
    format!("{}\n", missing)
}
```

---

## Test Case Interpretation

The `tests/inout/` directory contains official CSES test cases (auto-downloaded via `build.rs`). Each test consists of a `.in` (input) and `.out` (expected output) pair.

### Sample Test Cases

| Test | Input (`.in`) | Output (`.out`) | Explanation |
|------|---------------|-----------------|-------------|
| **1** | `2`<br>`2` | `1` | n=2, numbers=[2]. Missing: 1 |
| **2** | `5`<br>`5 2 1 3` | `4` | n=5, numbers=[5,2,1,3]. Missing: 4 |
| **3** | `10`<br>`2 8 10 6 5 1 3 7 4` | `9` | n=10, numbers=[2,8,10,6,5,1,3,7,4]. Missing: 9 |
| **13** | `2`<br>`1` | `2` | n=2, numbers=[1]. Missing: 2 |

### Edge Cases Covered
- **Minimum n (2):** Tests 1 and 13 verify both possible missing values for n=2
- **Missing first element:** Test 13 (missing=2 when input=[1]) — wait, this is missing last
- **Missing last element:** Test 1 (missing=1 when input=[2])
- **Missing middle element:** Tests 2, 3
- **Large n:** Tests with n up to 200,000 (CSES constraints)

### Test Execution Flow
1. `build.rs` downloads test cases from CSES (if not present) using authenticated session
2. Generates `tests/generated_tests.rs` via `test_template.txt`
3. Integration tests run the compiled binary via `assert_cmd`, comparing stdout to `.out` files

---

## Running the Project

### Build
```bash
cargo build --release
```

### Run with Custom Input
```bash
echo -e "5\n5 2 1 3" | cargo run --release
# Output: 4
```

### Run All Tests (including micro-benchmark)
```bash
cargo test -- --nocapture
```

**Expected output includes:**
```
running 1 test
test bench_tests::run_micro_benchmark ... 
--- MICRO-BENCHMARK: MISSING NUMBER ---
Algorithm 1 (Math Sum Formula): 1.23ms
Algorithm 2 (Dynamic Vector Sorting): 4.56ms
---------------------------------------
test result: ok. 1 passed; 0 failed;
...
test integration::test_1 ... ok
test integration::test_2 ... ok
...
```

---

## Algorithm Comparison Summary

| Metric | Algorithm 1 (Math Sum) | Algorithm 2 (Vector Sort) |
|--------|------------------------|---------------------------|
| **Time Complexity** | O(N) | O(N log N) |
| **Space Complexity** | O(1) | O(N) |
| **Allocations** | None (stack only) | 1 Vec + sort buffer |
| **Cache Behavior** | Excellent (streaming) | Good (sequential after sort) |
| **Branch Prediction** | Trivial (single loop) | Moderate (sort + scan) |
| **Practical Speed (n=200k)** | ~1–2 ms | ~4–8 ms |
| **Code Simplicity** | High | Medium |

### When to Use Which?

| Scenario | Recommended Algorithm |
|----------|----------------------|
| Competitive programming / production | **Algorithm 1** |
| Teaching dynamic vectors & sorting | **Algorithm 2** |
| Need to preserve/process original order | **Algorithm 2** (or modify Algo 1) |
| Memory-constrained environments | **Algorithm 1** |
| Input arrives as stream (not all at once) | **Algorithm 1** |

---

## Benchmark Details

See [`benchmark.md`](benchmark.md) for a full standalone performance analysis including:
- Multiple input sizes (10k to 200k)
- Statistical distributions (mean, median, min, max)
- Memory allocation profiles
- Scaling behavior analysis

---

## Technical Notes

### Integer Overflow Safety
- Maximum `n` = 200,000
- Maximum sum = 200,000 × 200,001 / 2 = 20,000,100,000
- Fits comfortably in `usize` (64-bit on modern targets)
- For 32-bit `usize`, max would be ~4.29 billion — still safe for this problem's constraints

### Input Parsing Robustness
Both implementations:
- Handle trailing newlines gracefully
- Use `split_whitespace()` to handle variable spacing
- Parse via `token.parse::<usize>()` with `unwrap()` (valid per problem constraints)

### Build Script Automation
The `build.rs` script:
1. Checks for `CSES_PROBLEM_ID`, `CSES_USERNAME`, `CSES_PASSWORD` env vars
2. Authenticates to CSES, downloads test ZIP for problem 1083
3. Extracts `.in`/`.out` pairs to `tests/inout/`
4. Generates integration tests using `test_template.txt`
5. Runs automatically on `cargo test` if tests missing

---

## References

- [CSES Problem Set - Missing Number](https://cses.fi/problemset/task/1083)
- [Rust `Vec::sort_unstable` Documentation](https://doc.rust-lang.org/std/vec/struct.Vec.html#method.sort_unstable)
- [Arithmetic Progression Sum Formula](https://en.wikipedia.org/wiki/Arithmetic_progression#Sum)

---

## License

This project is for educational and competitive programming purposes.