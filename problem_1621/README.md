# CSES 1621: Distinct Numbers (Rust Implementation)

This project contains a complete solution for the **Distinct Numbers** problem from the [CSES Problem Set](https://cses.fi/problemset/task/1621), featuring dual-algorithm implementations, official CSES integration tests, and a performance benchmark suite.

---

## Problem Statement

**Task**: Given an array of `N` integers, count the number of distinct values.

**Input Format**:
- First line: Integer `N` (1 ≤ N ≤ 2×10⁵)
- Second line: `N` integers `x₁, x₂, ..., xₙ` (1 ≤ xᵢ ≤ 10⁹)

**Output Format**: A single integer — the count of distinct values in the array.

**Example**:
```
Input:
10
1 1 1 1 1 1 1 1 1 1

Output:
1
```

---

## Project Structure

```text
problem_1621/
├── Cargo.toml              # Package configuration & dependencies
├── benchmark.md            # Detailed performance analysis report
├── README.md               # This documentation
├── build.rs                # Test generator (downloads official CSES tests)
├── test_template.txt       # Integration test template
├── src/
│   ├── main.rs             # Algorithm 1: BTreeSet Deduplication (Primary)
│   └── alternative.rs      # Algorithm 2: Vector Sorting + Linear Scan
├── tests/
│   ├── cses_tests.rs       # Integration test harness (auto-generated)
│   └── inout/              # Official CSES test cases (15 pairs)
│       ├── 1.in / 1.out    # Small: all identical (N=10)
│       ├── 2.in / 2.out    # Small: all distinct (N=10)
│       ├── 3.in / 3.out    # Small: mixed duplicates (N=10)
│       ├── 4.in / 4.out    # Large: all identical (N=200,000)
│       ├── 5.in / 5.out    # Large: all distinct (N=200,000)
│       └── 6-15.in/out     # Various edge cases & distributions
```

---

## Dual Algorithm Implementations

To satisfy examination requirements, this project implements and compares two distinct algorithmic strategies for counting unique elements.

### Algorithm 1: BTreeSet Deduplication (`src/main.rs`)

```rust
pub fn solve(input: &str) -> String {
    let mut lines = input.lines();
    // Parse N (unused, but validates format)
    let _n = match lines.next() { ... };
    let second_line = match lines.next() { ... };

    let mut set = BTreeSet::new();
    for token in second_line.split_whitespace() {
        if let Ok(val) = token.parse::<i64>() {
            set.insert(val);  // Automatic deduplication + ordering
        }
    }
    format!("{}\n", set.len())
}
```

**Strategy**: Parse input tokens and insert them into a `BTreeSet<i64>`. Duplicate elements are automatically discarded upon insertion (set semantics). The final set length yields the distinct count.

**Complexity**:
- Time: **O(N log N)** — Each of N insertions takes O(log M) where M ≤ N is current set size
- Space: **O(N)** — Stores each unique element once in a balanced BST

**Characteristics**:
- ✅ Declarative logic with automatic ordering and uniqueness guarantees
- ✅ Maintains sorted order intrinsically (useful for follow-up queries)
- ✅ Online algorithm — can process streaming input incrementally
- ❌ Heap-allocated tree nodes → pointer chasing → cache misses
- ❌ Higher constant factors due to allocation overhead

**Why `BTreeSet`?** Unlike `HashSet`, `BTreeSet` provides deterministic performance (no hash DOS) and maintains sorted order, which aligns with the problem's potential extensions (e.g., "print distinct numbers in sorted order").

---

### Algorithm 2: Dynamic Vector Sorting + Linear Scan (`src/alternative.rs`)

```rust
#[allow(dead_code)]
pub fn solve(input: &str) -> String {
    let mut lines = input.lines();
    let _n = match lines.next() { ... };
    let second_line = match lines.next() { ... };

    let mut nums: Vec<i64> = second_line
        .split_whitespace()
        .filter_map(|x| x.parse().ok())
        .collect();

    if nums.is_empty() {
        return String::from("0\n");
    }

    nums.sort_unstable();  // In-place introsort (quicksort + heapsort fallback)
    let mut distinct_count = 1;
    for i in 1..nums.len() {
        if nums[i] != nums[i - 1] {
            distinct_count += 1;
        }
    }
    format!("{}\n", distinct_count)
}
```

**Strategy**: Collect all elements into a `Vec<i64>`, sort using Rust's `sort_unstable()` (introsort), then execute a single linear pass counting elements that differ from their predecessor.

**Complexity**:
- Time: **O(N log N)** — Dominated by sort; linear scan is O(N)
- Space: **O(N)** — Contiguous vector allocation

**Characteristics**:
- ✅ Contiguous memory → optimal CPU cache locality
- ✅ `sort_unstable()` avoids allocation & uses introsort (O(N log N) worst-case)
- ✅ Lower constant factors; typically 2-3× faster in practice
- ✅ Simpler memory model (single allocation)
- ❌ Not an online algorithm — requires all input upfront
- ❌ Loses original order (irrelevant for this problem)

**Why `sort_unstable`?** For primitive integers, stability is unnecessary. `sort_unstable` uses pattern-defeating quicksort (pdqsort), which is faster than stable merge sort and has no allocation overhead.

---

## Test Suite Interpretation

The project includes **15 official CSES test cases** downloaded automatically via `build.rs`. These cover the full spectrum of input distributions:

| Test | N | Distribution | Expected | Purpose |
|------|---|--------------|----------|---------|
| `1` | 10 | All identical (`1 1 1...`) | 1 | Minimum distinct count |
| `2` | 10 | All distinct (`1..10` shuffled) | 10 | Maximum distinct count |
| `3` | 10 | Mixed duplicates (`5 9 5 5 10...`) | 6 | Typical case |
| `4` | 200,000 | All identical | 1 | Large N, minimum distinct |
| `5` | 200,000 | All distinct (permutation) | 200,000 | Large N, maximum distinct |
| `6-10` | 5K–50K | Various densities | Varies | Medium-scale stress |
| `11-15` | 100K–200K | Various densities | Varies | Large-scale stress |

### Key Test Insights

1. **Test 1 & 4 (All Identical)**: Stress-test deduplication logic. Algorithm 1 inserts 1 element N times (BTreeSet handles duplicates gracefully). Algorithm 2 sorts then scans — `sort_unstable` on already-sorted data is fast.

2. **Test 2 & 5 (All Distinct)**: Stress-test memory allocation & uniqueness. Algorithm 1 allocates N tree nodes. Algorithm 2 allocates one contiguous vector of N elements — significantly faster.

3. **Test 3 (Mixed)**: Realistic distribution with ~60% duplication. Both algorithms perform identically in output.

4. **Tests 6-15**: Progressive scaling validates O(N log N) behavior. No test exceeds N=200,000 (problem constraint).

### Test Execution

The `build.rs` script:
1. Downloads official test zip from CSES (requires `CSES_USERNAME`/`CSES_PASSWORD` env vars)
2. Extracts `.in`/`.out` pairs to `tests/inout/`
3. Generates `tests/cses_tests.rs` using `test_template.txt`
4. Each test runs the compiled binary via `assert_cmd`, piping input via stdin

---

## Running Tests & Benchmarks

### Standard Test Suite (Official CSES Cases)
```bash
cargo test --test cses_tests
```

### Micro-Benchmark (Inline, Synthetic Data)
```bash
cargo test -- --nocapture run_micro_benchmark
```

**Benchmark Parameters** (defined in `main.rs`):
- N = 200,000
- Values: `i % 50,000` for i in 0..200,000 → 4× repetition, 50,000 distinct values
- Measures both algorithms on identical input

### Sample Benchmark Output
```
--- MICRO-BENCHMARK: DISTINCT NUMBERS ---
Algorithm 1 (BTreeSet): 45.2ms
Algorithm 2 (Sorting + Linear Scan): 18.7ms
-----------------------------------------
```
*Algorithm 2 typically outperforms Algorithm 1 by 2-3× due to cache locality.*

---

## Performance Analysis Summary

| Factor | Algorithm 1 (BTreeSet) | Algorithm 2 (Sort + Scan) |
|--------|------------------------|---------------------------|
| **Theoretical Time** | O(N log N) | O(N log N) |
| **Theoretical Space** | O(N) | O(N) |
| **Memory Layout** | Scattered heap nodes | Contiguous array |
| **Cache Behavior** | Poor (pointer chasing) | Excellent (sequential scan) |
| **Allocation Count** | N allocations (1 per node) | 1 allocation (vector) |
| **Sort Stability** | N/A (tree maintains order) | Unstable (irrelevant for ints) |
| **Online Capable** | Yes | No |
| **Real-World Speed** | Baseline | **2-3× faster** |

### Why Algorithm 2 Wins in Practice

1. **Memory Locality**: A `Vec<i64>` stores 8-byte integers contiguously. A 200K-element vector fits in ~1.6 MB (L2/L3 cache friendly). `BTreeSet` nodes are ~48 bytes each scattered across the heap.

2. **Allocation Overhead**: `BTreeSet::insert` allocates a new node for every *unique* element (up to N). `Vec::push` amortizes to zero allocations after initial growth.

3. **Sorting Efficiency**: `sort_unstable()` (pdqsort) exploits instruction-level parallelism and branch prediction. Tree insertion has unpredictable branches (left/right traversal).

4. **Scan Phase**: The linear scan after sorting is a tight loop with perfect prefetching. Tree iteration requires pointer dereferences.

---

## Dependencies

| Crate | Purpose |
|-------|---------|
| `std` | Core implementation (no external deps for algorithms) |
| `assert_cmd` | Integration testing (binary execution) |
| `reqwest` + `scraper` + `zip` | `build.rs`: Download CSES tests |
| `dotenvy` | `build.rs`: Load credentials from `.env` |

---

## Build & Run

```bash
# Build release binary
cargo build --release

# Run manually
echo -e "5\n1 2 2 3 3" | ./target/release/problem_1621
# Output: 3\n
```

---

## License

MIT License — Educational/reference implementation for CSES 1621.