## For what ?
To see if the `balancer` is enabled in your cluster.

## Settings
- See [here](https://github.com/Lujeni/mongoop/wiki/Available-triggers#common) for the parameters.
```yaml
balancer_triggers:
  balancer_enabled:
    type: webhook
    state: True
    params:
      method: get
      url: http://centreon.foo.com
      http_params:
        hostname: foo
        check_name: mongoop.foo.balancer
        code: 0
        msg: 'the balancer is enabled'

  balancer_disabled:
    type: webhook
    state: False
    params:
      method: get
      url: http://centreon.foo.com
      http_params:
        hostname: foo
        check_name: mongoop.foo.balancer
        code: 2
        msg: 'the balancer is disabled'
```

## Triggers availabled
- See [Here](https://github.com/Lujeni/mongoop/wiki/Available-triggers#actions-by-check)

