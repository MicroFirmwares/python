# python
# --- Задача 5.1 ---
a = int(input())
b = int(input())

for x in range(a, b + 1):
    print(x, end=" ")
print("\nКоличество:", b - a + 1)


# --- Задача 5.2 ---
a = int(input())
b = int(input())

count = 0
for x in range(b - 1, a, -1):
    print(x, end=" ")
    count += 1
print("\nКоличество:", count)


# --- Задача 5.3 ---
a = float(input())
n = int(input())

res = 1.0
for _ in range(n):
    res *= a
print(res)


# --- Задача 5.4 ---
a = float(input())
n = int(input())

power = 1.0
for _ in range(1, n + 1):
    power *= a
    print(power)


# --- Задача 5.5 ---
a = float(input())
n = int(input())

total = 1.0
power = 1.0
for _ in range(n):
    power *= a
    total += power
print(total)


# --- Задача 5.6 ---
a = float(input())
n = int(input())

total = 1.0
term = 1.0
for _ in range(n):
    term *= -a
    total += term
print(total)


# --- Задача 6.1 ---
total = 0.0
for _ in range(10):
    total += float(input())
print(total / 10)


# --- Задача 6.2 ---
n = int(input())

total = 0.0
prod = 1.0
for _ in range(n):
    x = float(input())
    total += x
    prod *= x

print("Сумма:", total)
print("Произведение:", prod)


# --- Задача 6.3 ---
n = int(input())

k = 0
for _ in range(n):
    x = int(input())
    if x % 2 == 0:
        print(x, end=" ")
        k += 1
print("\nКоличество:", k)


# --- Задача 6.4 ---
n = int(input())

k = 0
for i in range(1, n + 1):
    x = int(input())
    if
