```python
word = input("Enter a word: ").strip()
print("Palindrome" if word.lower() == word.lower()[::-1] else "Not a palindrome")
```g