## For what ?
To see if the `balancer` is enabled in your cluster.

## Settings
- parameters:
    + ``enabled``: balancer state (True/False).
    + ``triggers``: list of triggers when the balancer state is not good.
```python
balancer = {
    'triggers': {
        # trigger this webhook when the balancer is enabled.
        'webhook': {
            'enabled': True,
            'method': 'post',
            'url': 'http://requestb.in/17qzafm1',
            'params': {'fizz': 'buzz'},
            'requests_params': {'verify': False},
        },
        # trigger this webhook when the balancer is disabled.
        'webhook_foo': {
            'enabled': False,
            'method': 'post',
            'url': 'http://requestb.in/17qzafm1',
            'params': {'fizz': 'buzz'},
            'requests_params': {'verify': False},
        }
    }
}
```

## Triggers availabled
* `webhook`
* `email`

