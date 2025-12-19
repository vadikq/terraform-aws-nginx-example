Terraform Module to provision an EC2 Instance that is running Nginx

Not intended for production use. Just showcasing how to create a public module on Terraform Registry

```hcl
terraform {

}

provider "aws" {
  region = "us-east-1"
}

module "nginx" {
	source = ".//terraform-aws-nginx-example"
	vpc_id = "vpc-00000000"
	my_ip_with_cidr = "MY_OWN_IP_ADDRESS/32"
	public_key = "ssh-rsa AAAAB..."
	instance_type = "t2.micro"
 	server_name = "nginx Example Server"
}

output "public_ip" {
  value = module.nginx.public_ip
}
```