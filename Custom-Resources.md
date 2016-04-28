## Custom Resources
- aws_ebs_volume
```ruby
aws_ebs_volume "ebs volume sample" do
  action [:create, :attach]
  region "ap-northeast-1"
  availability_zone "ap-northeast-1c"
  device '/dev/xvdb'
  volume_type 'gp2'
  size 20
  instance_id node['ec2']['instance-id']
end
```

- aws_route53_rrset
- require: `region, hosted_zone_id, type, value`
- option: `ttl, failover, health_check_id, traffic_policy_instance_id`
```ruby
aws_route53_rrset "route53 rrset sample" do
  action :create
  region "ap-northeast-1"
  hosted_zone_id "Z333TG13XXXXX"
  name    "node01.kammy.com."
  type    "A"
  ttl     300
  value   "10.0.0.1" # String or Array
end
```

- aws_route53_rrset_alias
```ruby
aws_route53_rrset_alias "route53 alias sample" do
  action :create
  region "ap-northeast-1"
  hosted_zone_id "Z333TG13UXXXXX"
  alias_hosted_zone_id "Z14GRHDCXXXXX"
  name    "node01.kammy.com."
  type    "A"
  ttl     300
  alias_target true
  dns_name "dualstack.adelb-000000.ap-northeast-1.elb.amazonaws.com."
end
```

- aws_ec2_instance(pre)
```ruby
aws_ec2_instance "ec2 instance sample pre" do
  action :create
  name "node01"
  region "ap-northeast-1"
  image_id "ami-59bXXXXX"
  security_group_ids ["sg-cda25XXX"]
  key_name "amazon"
  instance_type "t2.micro"
  device_name "/dev/xvda"
  volume_size 10
  subnet_id "subnet-aab95XXX"
  iam_instance_profile "web-proxy"
  tags [ {"key" => "value"}, {"created" => "kammy"} ]
end
```