def add_one(lst):
    num = int("".join(map(str, lst)))
    num = num + 1
    return list(map(int, str(num)))

print(add_one([1, 2, 3]))
