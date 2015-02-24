Supported scripts
----------

### Press hardware button
Script starting with "mobile:" prefix supports following commands:
* `start` - simulate pressing Start/Windows hardware button
* `search` - simulate pressing Search hardware button

Examples
```python
self.driver.execute_script("mobile: start")
self.driver.execute_script("mobile: search")
```

### Use Automation.Peers.PatternInterface on element
Script starting with "automation:" prefix supports following commands:
* `invoke` - send a request to activate a control and initiate invoke action

Examples
```python
app_bar_button = self.driver.find_element_by_id("GoAppBarButton")
self.driver.execute_script("automation: invoke", app_bar_button)
```

### Set property on element
Script starting with "attribute:" prefix supports following commands:
* `set` - sets property on elemenet to specified value, script arguments:
 * `element` - WebElement on wich attribute will be set
 * `attribute name` - property name to be set, nested property can be set using dot syntax, e.g., for "Background.Opacity"
 * `value` - value to be set

Examples
```py
text_box = self.driver.find_element_by_id('MyTextBox')
self.driver.execute_script("attribute: set", text_box, 'Width', 10)
self.driver.execute_script("attribute: set", text_box, 'Background.Opacity', 0.3)
```