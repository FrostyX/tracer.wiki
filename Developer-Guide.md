## Python
Tracer is build on Python 2.7 because this version is most spread on linux systems. Besides basic python, tracer requires its few packages:
- [psutil](https://code.google.com/p/psutil/) - For getting informations about processes, memory, etc
- [beautifulsoup](http://www.crummy.com/software/BeautifulSoup/bs4/doc/) - For parsing user defined xml files such as `data/applications.xml` and `data/rules.xml`


## Coding style
If you want to contribute and write some code, I will strictly insist on these rules

1. Use **tabs** for indentation
	- Tabs are meaningful - 1 tab = 1 logical level
	- Everyone can view the one same tab with different width
	- Easier to work with
2. Use **spaces** for aligning
	- There is no way how to correctly align with tabs
3. Use camelCase for naming files, CamelCase for classes, underscore\_case for methods and variables
4. There are no access modifiers, so use prefix \_ for private things


There is an example code following our coding style

```python
class Rpm(IPackageManager):

	def packages_newer_than(self, unix_time):
		packages = []
		for t in self._transactions_newer_than(unix_time):
			# Append every package in transaction into `packages`
			...
		return packages

	def _transactions_newer_than(self, unix_time):
		...
```
