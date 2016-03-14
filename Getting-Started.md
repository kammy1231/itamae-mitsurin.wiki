## Installation

Add this line to your Gemfile:

```ruby
gem 'itamae-mitsurin'
```

And then execute:

```
$ bundle
```

Or install it yourself as:

```
$ gem install itamae-mitsurin
```

## Initial setup

```
$ mkdir [project-dir]
$ cd [project-dir]
$ manaita init
$ rake -T
```

## Node Attributes
Attribute of the application order, recipes , environment , node.  
Attribute is most priority of that is node JSON.
- environments
Create an environment attribute to read in JSON
- environments/env-example.json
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

- node
To create a node attribute to read in JSON
- nodes/node-example.json
```
{
  "run_list": [
    "recipe[httpd]"
  ],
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
- recipes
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
- Results example of attribute has been applied
```
{
  "environ
}
```