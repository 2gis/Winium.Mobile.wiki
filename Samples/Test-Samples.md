This article is a stub. Please help us improve it.

Python
======

```python
# put it in setUp
self.driver = webdriver.Remote(command_executor='http://localhost:9999',
	                           desired_capabilities={'app': 'C:\\testApp.appx'})
# put it in test method body
element = self.driver.find_element_by_id('SetButton')
element.click()
assert 'CARAMBA' == self.driver.find_element_by_id('MyTextBox').text
```

C#
==
```c#
```
