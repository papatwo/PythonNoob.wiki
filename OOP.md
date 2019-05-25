# 类class
> Usually, we don’t think much about the creation and destruction of variables, but often as our objects become more complex, we need to take some action within the object to set things up as the object is constructed and possibly clean things up as the object is discarded.

随着对象的复杂程度增加，我们要考虑在创建class的时候让对象意识到被construct和discard。
```python
class PartyAnimal:
	def __init__(self): # 属于该类的obj被创建
		pass

	def __del__(self): # 当该obj被assign新value的时候自动call discard method
		pass
```