```python
# Method Resolution Order (MRO) The order of multiple oop
class A:
	def x(self): print('A')

class B:
	def x(self): print('B')

class C(A, B):
	pass
	
print(C.__mro__) # (<class '__main__.C'>, <class '__main__.A'>, <class '__main__.B'>, <class 'object'>)

c = C()
c.x() # A
```

### Protection

```python
# protected and private
class MyClass:
   _protected_variable = 10
   def _protected_method(self): pass
   
   __private_variable = 15 # --> _ClassName__private_variable
   def __private_method(self): pass

# getter and setter
class MyClass:
   def __init__(self, x):
        self.x = x

    @property
    def x(self):
        return self.__x

    @x.setter
    def x(self, x):
		    self.__x = x
		    
# old version af setting getter and setter
class MyClass:
		def __init__(self, x):
        self.__set_x(x)

    def __get_x(self):
        return self.__x

    def __set_x(self, x):
		    self.__x = x
		    
		 x = property(__get_x, __set_x)
```

### **Introspection**

```python
# dir(): list of available names(objects)
lst = [1, 2, 3]
print(dir(lst))

dir()
dir([1,2])

if 'time' not in dir():
		import time
```

```python
"""type(): everything in python is object. even classes. the type is also a class
who creates classes: type
who creates 42: int
who creates int: type
who creates type: itself"""

def init_A(self):
		self.x = 10

A = type('A', (), {'__init__': init_A})
a = A()
a.x # 10
```

```python
isinstance(2, int)
isinstance(num, (int, float))
```

```python
class A:
	pass
issubclass(A, object)
```

```python
class MyClass:
    x = 10

    def method(self):
        pass

obj = MyClass()

print(hasattr(obj, 'x'))       # True
print(hasattr(obj, 'method'))  # True
```