Supported scripts
----------

#### Press hardware button
Script starting with "mobile:" prefix supports following commands:
* `start` - simulate pressing Start/Windows hardware button
* `search` - simulate pressing Search hardware button

Examples
```python
self.driver.execute_script("mobile: start")
self.driver.execute_script("mobile: search")
```

#### Use Automation.Peers.PatternInterface on element
Script starting with "automation:" prefix supports following commands:
* `invoke` - send a request to activate a control and initiate invoke action

Examples
```python
app_bar_button = self.driver.find_element_by_id("GoAppBarButton")
self.driver.execute_script("automation: invoke", app_bar_button)
```