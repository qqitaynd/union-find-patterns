# Union Find Template: Why Path Compression and Union by Rank? Which LeetCode Problems Need It? (Python & C++ Code to Copy, 4 Patterns, 5 Problems)

Most union-find problems on LeetCode need exactly one class: a fifteen-line Python template with path compression and union by rank. This post gives you that code plus the C++ equivalents, explains why both optimizations exist, and maps the template onto five high-frequency problems (547, 684, 721, 1319, 990), including the implementation details that actually trip people up: 1-indexed arrays, two-pass processing, and using the union return value as a cycle detector.

> **Quick take:** the template below is free and complete. You don't need to pay anyone to solve disjoint-set problems. If you also want a paid system that trains pattern recognition across ~48 reusable templates and 300 curated problems, AlgoMonster's Pro plan runs **$99/year** with a **$189 lifetime** option (figures verified on its pricing page in October 2026). 👉 [check AlgoMonster's current Pro pricing](https://algo.monster/subscribe?fpr=li69)

## AlgoMonster plans: what you'd pay, and two honest caveats

Since this article sits at the intersection of "free template" and "structured pattern training," here are all three plans currently shown on AlgoMonster's subscribe page, checked in October 2026:

| Plan | What you get | Price | Billing | Link |
| --- | --- | --- | --- | --- |
| Free | Limited AI assistant usage, community support, free lessons | $0 | Free | [AlgoMonster free tier](https://algo.monster?fpr=li69) |
| Pro Yearly | Core patterns, ~48 reusable templates, 300 curated problems, company question banks, AI coding interview practice, Low-Level Design, LLM Fundamentals, Agentic Workflows, Discord | $99/year (≈$8.25/month) | Annual | [Pro Yearly on the subscribe page](https://algo.monster/subscribe?fpr=li69) |
| Pro Lifetime | Same Pro content as a one-time payment, with free updates | $189 one-time (list $378) | One-time | [Pro Lifetime on the subscribe page](https://algo.monster/subscribe?fpr=li69) |

Three things worth knowing before paying. First, there is **no monthly plan**, so full access means committing to at least a year up front. Second, the Terms and Conditions page had **no refund, cancellation, or renewal section** when checked on October 14, 2026; user reports on AlgoMonster's own forum say canceling stops only the next billing period, and refunds have been obtained by emailing support@algo.monster, though not reliably. Third, the prices move: third-party reviews published within the same year quote anywhere from $119 to $149 annually for Pro, so treat any figure, including the ones above, as that day's price. Specialized partner courses, such as Quant SWE Interview Prep, are sold separately.

If you're comfortable with annual-only billing, 👉 [open AlgoMonster's subscribe page to confirm today's numbers](https://algo.monster/subscribe?fpr=li69) before deciding.

## The union find template (Python)

python
class UnionFind:
    def __init__(self, n: int):
        self.parent = list(range(n))  # each node starts as its own parent
        self.rank = [0] * n           # upper bound on tree depth

    def find(self, x: int) -> int:
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # path compression
        return self.parent[x]

    def union(self, x: int, y: int) -> bool:
        px, py = self.find(x), self.find(y)
        if px == py:
            return False  # already in the same set
        if self.rank[px] < self.rank[py]:
            px, py = py, px
        self.parent[py] = px  # attach shorter tree under taller tree
        if self.rank[px] == self.rank[py]:
            self.rank[px] += 1
        return True


Note the return value: `union` returns `True` when a merge actually happened and `False` when x and y were already connected. That boolean is not decoration; it's the cycle detector for problem 684 below.

Two common extensions:

python
def connected(self, x: int, y: int) -> bool:
    return self.find(x) == self.find(y)

def count_components(self) -> int:
    return sum(1 for i in range(len(self.parent)) if self.find(i) == i)


If you need component sizes (useful for problems that ask about the largest group), add `self.size = [1] * n` in the constructor and one line inside `union` right after the merge: `self.size[px] += self.size[py]`.

## C++ union find templates: three flavors

**Minimal version** (path compression only, no union by rank):

cpp
class UnionFind {
    vector<int> parent;
public:
    UnionFind(int n) {
        parent.resize(n);
        for (int i = 0; i < n; i++) parent[i] = i;
    }
    int find(int x) {
        if (x == parent[x]) return x;
        return parent[x] = find(parent[x]); // path compression
    }
    void Union(int u, int v) {
        int pu = find(u), pv = find(v);
        if (pu != pv) parent[pu] = pv;
    }
};


This version skips union by rank. It passes most problems because compression alone keeps trees flat in practice, but if you want the same guarantees as the Python version, add a rank array.

**Compact competitive style:** one vector, where a negative value marks a root and stores the set size, and a positive value stores the parent. The root lookup compresses to a single line:

cpp
int root(int x) { return p[x] < 0 ? x : p[x] = root(p[x]); }


**Non-integer elements:** when your items are strings or arbitrary keys rather than `0..n-1`, you need a hash-map-based variant: map each element to an id, then keep parent, size, and rank in the map. A well-known gist implements this with GCC's `__gnu_pbds::gp_hash_table`, but its `findSet` has an undefined return path when the element doesn't exist, so treat it as a design reference rather than production code. There's also a standalone MIT-licensed C++ library (liavbarsheshet/union-find, C++11+) with `MakeSet`/`FindSet`/`Join` and an optimization policy; note that its documentation quotes amortized O(log n)/O(log*(n)) for `FindSet`, which is the library's own yardstick and differs from the theoretical bound in the next section.

## Why path compression and union by rank both exist

Without path compression, `find` may walk the entire parent chain, which is O(n) in the worst case. With it, subsequent finds on the same path are O(1). Without union by rank, careless merging can build a tree shaped like a linked list, again O(n) per operation. The rank rule ("always attach the shorter tree under the taller tree") keeps tree height at O(log n). Together they give this:

| Operation | With both optimizations |
| --- | --- |
| find | O(α(n)) ≈ O(1) |
| union | O(α(n)) ≈ O(1) |
| connected check | O(α(n)) ≈ O(1) |
| space | O(n) |

Here α(n) is the inverse Ackermann function, which grows so slowly that α(n) ≤ 4 for any practical input size. That's why the template feels constant-time even on large inputs.

## Four patterns, five problems

Every union-find problem falls into one of four shapes:

| Pattern | Use when | Invariant |
| --- | --- | --- |
| Connected components | count or query connectivity | each union reduces component count by 1 |
| Cycle detection | find redundant edges | union returns False = cycle found |
| Equivalence grouping | group equivalent items | map items to indices, then union |
| Network operations | minimum moves to connect everything | components − 1 unions needed |

### LC 547 Number of Provinces (connected components)

Start with `components = n` and decrement on every successful union. Since the input is an adjacency matrix, scan only the upper triangle; the matrix is symmetric and scanning it twice just wastes half your time. Example `[[1,1,0],[1,1,0],[0,0,1]]` → 2. Time is O(n² × α(n)) ≈ O(n²).

### LC 684 Redundant Connection (cycle detection)

Two gotchas here. Nodes are 1-indexed, so allocate `n + 1` for both `parent` and `rank`, or you'll get an index error on node n. And the problem asks for the LAST edge that creates a cycle; since you process edges in order, the first union that returns `False` is exactly that edge. Example `[[1,2],[1,3],[2,3]]` → `[2,3]`, because by the time you reach edge [2,3], nodes 2 and 3 already share a root. Time O(n × α(n)).

### LC 721 Accounts Merge (equivalence grouping)

Build a dictionary `email_to_account` mapping each email to the first account index that has it. When an email shows up again under a different account, union the two account indices. Then collect emails under `find(account_idx)` roots and output `[name] + sorted(emails)`. Union-Find handles the transitive case (A shares an email with B, B with C, so all three merge) without any extra logic. Time O(n × k × α(n)), where k is the average number of emails per account.

### LC 1319 Number of Operations to Make Network Connected (network operations)

Check `len(connections) < n - 1` first and return −1 if true; with too few cables, no amount of rewiring helps. Otherwise the answer is `components − 1`: a tree needs n−1 edges, and redundant cycle edges can be moved to connect the remaining components. For n=6 with 5 edges, two unions turn out redundant, so the answer is 2. Time O(E × α(n)).

### LC 990 Satisfiability of Equality Equations (two passes)

With 26 lowercase letters, start from `parent = list(range(26))`. The key is processing order: pass 1 unions every `a == b` pair; pass 2 then checks every `x != y` and returns False if `find(x) == find(y)`. The two passes are mandatory because equality is transitive (a==b, b==c implies a==c), so all equality relationships must be built before any inequality is tested. Example `["a==b","b!=c","c==a"]` → False. Edge cases worth knowing: `["a!=a"]` → False, and `["a==a"]` is a union no-op.

The same four patterns cover LC 200, 323, 261, 685, 839, 1202, 1579, and 1101 if you want more reps.

## Which version to use, and whether to pay for anything

- Elements are integers 0..n−1 → the array template above, done.
- Need component sizes → add the size array (one line of state, one line in union).
- Elements are strings or arbitrary keys → the hash-map variant, or the MIT library mentioned earlier.
- You grind the occasional problem → the free code above is all you need; free templates are everywhere online, and nobody should pay just to obtain one.

The paid case is narrower: recognizing which pattern a wordy story problem calls for, and drilling that recognition until it's automatic. AlgoMonster is built around exactly that, with roughly 48 reusable templates, 300 curated problems, a flowchart that maps a new problem to its pattern, and speedrun drills. One honest limitation from independent reviews: the template approach helps most when a live question fits a pattern you've drilled, and can leave you stuck when it doesn't, so pair the drills with unfamiliar free LeetCode problems. If that trade sounds right to you, 👉 [browse AlgoMonster's template library and curated problem set](https://algo.monster/special-offer?fpr=li69).

Final rule of thumb: copy the Python template, solve 547 and then 684. If both feel mechanical within an hour, you're set; the free code covers the whole topic. If pattern recognition is the bottleneck rather than the data structure, that's what a pattern-first course trains. Before buying, confirm the live price on the subscribe page (the numbers move) and set a renewal reminder, since there's no published refund policy. 👉 [start with AlgoMonster's free plan and see whether the template style sticks before paying for a year](https://algo.monster/subscribe?fpr=li69)
