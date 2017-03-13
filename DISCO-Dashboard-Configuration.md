In the DISCO dashboard repository, [setup_guide.md](https://github.com/icclab/disco-dashboard/blob/master/setup_guide.md) explains the configuration process in the second part. The single configuration file which has to be adjusted can be found under config/application.yml. Just the DISCO Backend endpoint is to be given: (the listed configuration assumes that the DISCO Backend is installed and running on the same system)

```
development:
  disco_ip: 'http://127.0.0.1:8888/disco/'
```

When running the dashboard, it is important to set the IP to bind to the right way. It can be found with the command `ifconfig`. The following command shows the version which binds to all network interfaces:
`rails s -b "0.0.0.0"`.

This command makes the dashboard accessible on the standard port 3000. If a different port is required, it can be set with the parameter `-p <port>`.