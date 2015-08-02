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

```python
triggers = {
    'nsca': {
        'threshold': 60,
        'monitoring_server': 'nagios.foo.com',
        'service': 'mongoop',
        'status': 'critical',
    }
}
```

### Sentry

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