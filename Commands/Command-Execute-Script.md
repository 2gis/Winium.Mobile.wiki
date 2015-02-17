[ExecuteScript command](https://code.google.com/p/selenium/wiki/JsonWireProtocol#/session/:sessionId/execute) supports only "mobile:" prefixed commands listed below.
* start- simulate pressing Start/Windows hardware button.
* search - simulate pressing Search hardware button.

Examples
```python
self.driver.execute_script("mobile: start")
self.driver.execute_script("mobile: search")
```