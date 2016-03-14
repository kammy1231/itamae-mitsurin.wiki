## Initial Setup

```
$ mkdir [project-dir]
$ cd [project-dir]
$ manaita init
$ Rake -T
```

## environments
Create an environment attribute to read in JSON
- env-example.json
```
{
 "environment": {
    "set": "instance",
    "ssh_port": "22",
    "ssh_user": "ec2-user",
    "ssh_key": "amazonaws.pem"
  },
  "attributes": {
    "docker": {
      "label": [
        "type=environment"
      ]
    }
  }
}
```