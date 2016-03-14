## Initial setup

```
$ mkdir [project-dir]
$ cd [project-dir]
$ manaita init
$ rake -T
```

## environments
Create an environment attribute to read in JSON
- env-example.json
```
{
 "environments": {
    "ssh_port": "22",
    "ssh_user": "ec2-user",
    "ssh_key": "amazonaws.pem"
  },
  "attributes": {
    "docker": {
      "label": [
        "type=nil"
      ]
    }
  }
}
```

## nodes
To create a node attribute to read in JSON
- node-example.json
```
{
  "environments": {
    "set": "env-example",
    "hostname": "node-example.example.com"
  },
  "attributes": {
    "docker": {
      "label": [
        "type=node-example"
      ]
    }
  }
}
```
## recipe attributes
To create a recipe attribute to read in JSON
- site-cookbooks/layer/httpd/attributes/default.json
```
{
  "attributes": {
    "httpd": {
      "ServerName": "kammy"
    }
  }
}
```