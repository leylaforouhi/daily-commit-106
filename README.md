def rotate_list(items, positions):
    positions = positions % len(items)
    return items[-positions:] + items[:-positions]

if __name__ == "__main__":
    numbers = [1, 2, 3, 4, 5]
    rotated = rotate_list(numbers, 2)

    print(f"Original list: {numbers}")
    print(f"Rotated list: {rotated}")
