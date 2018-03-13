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
$ mkdir -p project-dir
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
    'your access key',
    'your secret'
)})
```

## Node Attributes
Attributes of the application order, `recipes <-> recipes -> environments -> nodes`   
Attributes is most priority of that is nodes.

- Create environment attributes in JSON format
- environments/env.json
```
{
 "environments": {
    "ssh_port": "22",
    "ssh_user": "ec2-user",
    "ssh_key": "amazonaws.pem"
  },
  "docker": {
    "type": "from environments"
  }
}
```

- Create node attributes in JSON format
- nodes/sample/node.example.com.json
```
{
  "run_list": [
    "recipe[docker]"
  ],
  "environments": {
    "set": "env",
    "hostname": "node.example.com"
  },
  "docker": {
    "type": "from nodes"
  }
}
```

- Create recipe attributes in JSON format
- site-cookbooks/a_layer/docker/attributes/default.json
```
{
  "docker": {
    "type": "from recipes"
  }
}
```

### How to Change Target
- You can select a directory under the `nodes` as a target
```
$ ls nodes/sample
node.example.com.json
$ rake -T sample
 INFO : Changed target mode 'sample'
rake itamae:node # Itamae to node.example.com
rake itamae:all # Itamae to all nodes
```

### Show Task list
```
$ rake -T
rake itamae:node # Itamae to node.example.com
rake itamae:all # Itamae to all nodes
```

### Run itamae task
```
$ rake itamae:node
Run Itamae to "node.example.com"
Run List to "_base, docker"
bundle exec itamae ssh -h node.example.com -u ec2-user -p 22 -i keys/amazonaws.pem -j tmp-nodes/sample/node.example.com.json --shell=bash site-cookbooks/_base/_base/recipes/default.rb site-cookbooks/a_layer/httpd/recipes/default.rb
itamae process ...
```
- Results example of attribute has been applied
- tmp-nodes/node.example.com
```
$ cat tmp-nodes/node.example.com.json
{
  "docker": {
    "type": "from nodes"
  },
  "environments": {
    "ssh_port": "22",
    "ssh_user": "ec2-user",
    "ssh_key": "amazonaws.pem",
    "set": "env",
    "hostname": "node.example.com"
  },
  "run_list": [
    "recipe[docker]"
  ]
}
```

## Serverspec
- Node you run the itamae will Serverspec is executable
- specfile: site-cookbooks/a_layer/docker/spec/default_spec.rb
```
$ rake spec:node-example
Run Serverspec to "node.example.com"
Run List to "_base, docker"
No examples found.

Finished in 0.00024 seconds (files took 0.22334 seconds to load)
0 examples, 0 failures
```