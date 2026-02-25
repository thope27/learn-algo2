# Distinct Element Sum Algorithm

A simple pseudocode implementation to find the sum of all elements that are unique to each of two provided sets.

## 📖 Description

This algorithm identifies the **Symmetric Difference** between two sets of integers. It calculates the sum of elements that exist in one set but are entirely absent from the other.



---

## 💻 Pseudocode Implementation
The following pseudocode outlines the procedural logic required to solve the problem using a nested loop approach.

Logic Walkthrough
The algorithm operates in two distinct passes to ensure full coverage of both sets:
1. The Left-to-Right ScanThe algorithm picks the first element of Set 1 and searches the entirety of Set 2
    .If the element is found, it is part of the intersection and is ignored.
    If the element is not found, it is unique to Set 1 and added to the sum.
2. The Right-to-Left ScanThe algorithm then picks the first element of Set 2 and searches Set 1.
If the element is not found in Set 1, it is unique to Set 2 and added to the sum.
### Example Trace
Input Sets:
Set 1: [3, 1, 7, 9]
Set 2: [2, 4, 1, 9, 3]

Step-by-Step Execution: 
1. Check 3: Present in Set 2? Yes (Skip)
2. Check 1: Present in Set 2? Yes (Skip) 
3. Check 7: Present in Set 2? No (Add 7 to Sum)
4. Check 9: Present in Set 2? Yes (Skip)
5. Check 2: Present in Set 1? No (Add 2 to Sum)
6. Check 4: Present in Set 1? No (Add 4 to Sum)
7. Check 1, 9, 3: All present in Set 1? Yes (Skip)

## Final Result: $7 + 2 + 4 = 13$
"# learn-algo2" 
