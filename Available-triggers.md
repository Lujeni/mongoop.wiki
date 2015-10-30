### Common
- same file to configure your triggers: ``/path/to/setting.py``
- all trigger need an ``threshold`` directive to be enabled.
- You can easily combine multiple (same) triggers with differents threshold.

### Killer
- Send a signal to mongodb to terminates an operation.
```python
triggers = {
    'killer': {'threshold': 120}
}
```
### Webhook
- Send a simple HTTP request.
- parameters:
    + ``url``: The target URL.
    + ``method``: The HTTP method.

- optionals parameters:
    + ``params``: Passing Parameters In URLs (**default**: {})
    + ``requests_params``: Kwargs of the `requests` module. (**default**: {})
```python
   'webhook': {
        'threshold': 240,
        'method': 'post',
        'url': 'http://requestb.in/17qzafm1',
        'params': {'fizz': 'buzz'},
        'requests_params': {'verify': False},
    }
```

### MongoDB
- Insert the slow operation in another database through bulk insert.
- Index is created on the ``opid`` field.
- optionals parameters:
    + ``database`` (**default**: mongoop)
    + ``collection`` (**default**: history)

```python
triggers = {
    'mongodb': {
        'threshold': 60,
        'database': 'mongoop',
        'collection': 'history'
    }
}
```

### Email
- Send a simple email.
- optionals parameters:
    + ``gmail`` (**default**: {})

```python
triggers = {
    'email': {
        'threshold': 60,
        'subject': 'Mongoop report',
        'from': 'mongoop@localhost',
        'to': 'root',
        'smtp_host': 'localhost',
    },
    'email': {
        'threshold': 60,
        'subject': 'Mongoop report',
        'from': 'mongoop@localhost',
        'to': 'sysadmin',
        'smtp_host': 'smtp.gmail.com:587',
        'gmail': {'user': 'foo', 'password': 'bar'}
    }
}
```
### NSCA
- Trigger to allow nagios service check results to be submitted via NSCA.
- optionals parameters:
    + ``status`` (**default**: warning)
    + ``host`` (**default**: current hostname)
```python
triggers = {
    'nsca': {
        'threshold': 60,
        'monitoring_server': 'nagios.foo.com',
        'service': 'mongoop',
        'status': 'critical',
        'host': 'srv1',
    }
}
```

### Sentry
- Trigger to allow message to be submitted via Sentry.
- You can customize the message with the field name of a slow operation.
- optionals parameters:
    + ``level`` (**default**: info)

```python
triggers = {
    'sentry': {
        'threshold': 80,
        'dsn': 'https://898weqe899qweqeq8:wqeqw8888@app.getsentry.com/76885',
        'message': 'mongoop slow operation :: {opid}',
        'level': 'info',
    }
}
```