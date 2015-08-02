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
    + gmail (default: {})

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

### Sentry