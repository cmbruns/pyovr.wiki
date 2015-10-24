## Return values vs. exceptions

Many OVR functions in the C++ API return a value of type `ovrResult`. The corresponding functions in the Python API do not return an ovrResult, but rather raise an exception, in the case where ovrResult was not `OVR_SUCCESS`.

For example, the C++ code

```c++
ovrResult result = ovr_Initialize(nullptr);
if (OVR_FAILURE(result))
    return;
```

becomes

```python
try:
    ovr.initialize(None)
except:
    return
