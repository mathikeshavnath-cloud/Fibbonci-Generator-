# Fibbonci-Generator
def fibonacci_generator():
    “””
    Infinite Fibonacci generator using yield.
    Yields one Fibonacci number at a time.
    “””
    a, b = 0, 1
    While True:
        Yield a
        a, b = b, a + b


# Main Program
If __name__ == “__main__”:
    Print(“=== Fibonacci Generator with yield ===”)
    try:
        terms = int(input(“Enter the number of terms: “))
        if terms <= 0:
            Print(“ Please enter a positive integer.”)
        Else:
            fib = fibonacci_generator()
            Result = [next(fib) for _ in range(terms)]
            Print(f”Fibonacci sequence with {terms} terms:”)
            Print(result)
    Except ValueError:
        Print(“ Invalid input! Please enter an integer.”)
