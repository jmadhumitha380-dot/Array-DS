# Array-DS
Practice program
A = [1, 2, 3, 4, 5]
N = len(A)

for i in range(N // 2):
    A[i], A[N - i - 1] = A[N - i - 1], A[i]

print("Reversed Array:) 
output:
Array: [5, 4, 3, 2, 1]
