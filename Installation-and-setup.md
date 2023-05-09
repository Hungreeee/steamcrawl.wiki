The following libraries are used in the package. Thus, the requirement of their installation must be met:

- pandas==1.5.1
- requests==2.29.0
- selenium-wire==5.1.0

You can download the package from PyPI using pip:

```python
pip install steamcrawl
```

Before starting, you need to obtain the value of the cookie `steamLoginSecure`. This can be done by opening DevTools (Ctrl + Shift + I) on steamcommunity.com, Application (on the task bar), Cookies:

![image](https://github.com/Hungreeee/steamcrawl/assets/46376260/2bb44928-0c5b-4776-8803-0688ea728580)

![image](https://github.com/Hungreeee/steamcrawl/assets/46376260/288a70b9-3e10-4938-969d-d2d8bf8608dc)

The package requires this value to be passed in order to return the data using the information related to you (for example currency). Please be aware that it is absolutely safe to put your `steamLoginSecure` into the program. The package does not attempt to record/send to another source any of your information; even with your `steamLoginSecure` value, there is nothing valuable another user can extract (for e.g make trades, credit card info, etc.) because Steam does not allow any important decisions being made throughout the API.