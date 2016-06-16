Configuring log levels in Juju:

1.25: 
```
juju set-env logging-config="<root>=DEBUG"
```

2.0: 
> juju set-model-config logging-config="<root>=DEBUG"

You can also set different logging levels for different packages in juju like this: