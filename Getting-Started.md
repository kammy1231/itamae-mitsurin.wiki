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

## New project
```
$ mkdir -p project-dir/logs
$ cd project-dir
$ manaita init
```

## New cookbook
```
$ manaita create cookbook [layer] [cookbook]
```
- Layer is to control the attributes of the order of application
- Example: create to `a_layer , b_layer , c_layer , z_itamae`  
In the case of the example is  
`a_layer_recipes -> b_layer_recipes -> c_layer_recipes -> z_itamae_recipes`

## Use AWS resouces
- using awscli
```
aws configure
```
- or: into site-cookbooks/_base/_base/recipes/default.rb
```
Aws.config.update({
  region: "ap-northeast-1",
  credentials: Aws::Credentials.new(
    'AKIAIYBJHGOGZ4CXXXXX',
    '0DeI0H3waRNNYF/XXXXXXXXXXXXXXXXXXXXXX'
)})
```

## Node Attributes
Attribute of the application order, `recipes -> recipes -> environment -> node`   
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
- site-cookbooks/a_layer/httpd/attributes/default.json
```
{
  "attributes": {
    "httpd": {
      "ServerName": "kammy"
    }
  }
}
```

- Task list
```
$ rake -T
rake itamae:node-example  # Itamae to node-example.server
```

- Run itamae task
```
$ rake itamae:node-example
Run Itamae to "node-example.server"
Role List to ""
Run List to "_base, httpd"
bundle exec itamae ssh -h node-example.server -u ec2-user -p 22 -i keys/amazonaws.pem -j tmp-nodes/node-example.server.json --shell=bash site-cookbooks/_base/_base/recipes/default.rb site-cookbooks/a_layer/httpd/recipes/default.rb
itamae process ...
```
- Results example of attribute has been applied
- tmp-nodes/node-example.server.json
```
$ cat tmp-nodes/node-example.server.json
{
  "attributes": {
    "httpd": {
      "ServerName": "kammy"
    },
    "docker": {
      "label": [
        "type=node-example"
      ]
    }
  },
  "environments": {
    "ssh_port": "22",
    "ssh_user": "ec2-user",
    "ssh_key": "amazonaws.pem",
    "set": "env-example",
    "hostname": "node-example.server"
  },
  "run_list": [
    "recipe[httpd]"
  ]
}
```

## Serverspec
- Node you run the itamae will Serverspec is executable
- specfile: site-cookbooks/a_layer/httpd/spec/default_spec.rb
```
$ rake spec:node-example
Run Serverspec to "node-example.server"
Run List to "_base, httpd"
No examples found.

Finished in 0.00024 seconds (files took 0.22334 seconds to load)
0 examples, 0 failures
```