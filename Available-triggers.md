### Common
- same file to configure your triggers: ``/path/to/setting.py``
- all trigger need an ``threshold`` directive to be enabled.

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
- parameters:
    + database
    + collection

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

### NSCA

### Sentry