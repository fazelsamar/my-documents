```bash
python -0 assert.py
	# None assertion will effect
```

[https://runflare.com/mirrors/pypi-mirror/](https://runflare.com/mirrors/pypi-mirror/)

[Refactoring](Refactoring.md)

[Python OOP](OOP.md)

```python
i = 1
print(f"{i}") # 1
print(f"{i = }") # i = 1
```

```python
# reraising exceptions
try:
    raise NameError('Name was not found.')
except NameError:
    print('A NameError was handled, but now it will be reraised.')
    raise # raise the last exception

print("This line won't be executed.")
#A NameError was handled, but now it will be reraised.
#Traceback (most recent call last):
#  File "/home/main.py", line 2, in <module>
#    raise NameError('Name was not found.')
#NameError: Name was not found.
```

```python
python -m pdb a.py # run python commandline debbuger
```