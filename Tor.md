```shell
❯ ai <Promt>
Traceback (most recent call last):
  File "/usr/share/ai-assistant/ai", line 84, in <module>
    response = doRequest(promp)
  File "/usr/share/ai-assistant/components/AIConnection.py", line 7, in doRequest
    data.read()
  File "/usr/share/ai-assistant/components/dataLoad.py", line 18, in read
    with open(FILE,'r') as file:
FileNotFoundError: [Errno 2] No such file or directory: 'preferences.json'
```

This error can be resolved by simply

```shell
ai -i
```