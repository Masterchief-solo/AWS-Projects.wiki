### Create a VPC
1. Select Services > VPC > VPC Dashboard
2. In the VPC console, select Create VPC

![vpc1](https://user-images.githubusercontent.com/90234449/178108435-d0633f5a-892e-460e-a27b-326cc266e4f5.png)

3. Give your VPC a name [eg. terra-vpc]
4. Set the IPv4 CIDR block to your preferred range [eg. 10.0.0.0/16

![vpc2](https://user-images.githubusercontent.com/90234449/178108565-81cd15c5-f550-4acb-b6c9-b2172128c5b7.png)

5. Click create VPC

### Create Public and Private subnets
1. In the VPC console, select Subnets from the navigation panel. Select Create Subnet.

![subnet1](https://user-images.githubusercontent.com/90234449/178108843-7d9699fe-029f-467c-aaea-1cf18f20d7c8.png)

2. Choose your recently created VPC from the dropdown menu.
3. Give your subnet a name [eg. private-subnet]
4. Select your Availability zone [eg. us-east-2a]
5. Add your IPv4 CIDR block range
6. Select **_Create subnet_**

![subnet2](https://user-images.githubusercontent.com/90234449/178109194-156919bc-6860-4378-919d-8e3c8d762cd5.png)

7. Repeat this process for all public and private subnets required for your infrastructure.

### Deploy an Internet Gateway

1. Select Internet gateways from the Navigation menu
2. Select Create internet gateway

![ig1](https://user-images.githubusercontent.com/90234449/178109623-a665c2d0-307a-46df-8163-299ddb3b9de8.png)

3. Give your internet gateway a name [eg. my-igw-1]
4. Select _**Create Internet Gateway**_
5. Attach the IGW to your VPC by selecting Actions > Attach to VPC > Select your VPC from the dropdown

### Provision a NAT Gateway
Note: this is for outbound connectivity

1. In the Navigation menu, select NAT gateways
2. Select **_Create NAT Gateway_**

![nat1](https://user-images.githubusercontent.com/90234449/178109793-eacd0cb1-619a-458d-8557-aaa998b7bbe7.png)

3. Give your NAT gateway a name [eg. my-nat-igw]
4. Assign a public subnet to your NAT gateway
5. Choose your connectivity type [eg. public or private]
6. Allocate elastic IP addresses
7. Select Create NAT gateway

### Create Route Tables

1. Select Route tables in the navigation menu
2. There is already a default route table that is created with the VPC. In this instance, we want to create a new route table.
3. Select Create route table
4. Give your route table a name
5. Click Create route table
6. Next, you need to associate your subnets with these route tables

![route1](https://user-images.githubusercontent.com/90234449/178111114-451a3752-6a5d-474c-a187-372d8839449a.png)

7. Edit Subnet Associations > Select all subnets you want to associate with this route table > Save associations
8. Add routes by selecting the route table > routes > edit routes
* For public, select the internet gateway. All resources in the public subnet will go out to the internet gateway.
* public = IGW
* private = NAT

![rt2](https://user-images.githubusercontent.com/90234449/178111380-60534bc7-b424-4c58-ac05-decc683fa4fc.png)

### Create Key Pairs

1. Navigate to the EC2 Dashboard
2. In the left-hand column, scroll to Network and Security > Click Key pairs
3. Click **_Create a Key Pair_**
4. Give your key pair a descriptive name
5. Choose the Key pair type:
   * RSA
   * ED25519
6. Select your private key format
   * .pem (For use with OpenSSH)
   * .ppk (For use with PuTTY

![keyPair1](https://user-images.githubusercontent.com/90234449/178363172-ccbde40e-f0bd-4aa3-9f59-2c6a9899db60.png)

7. Click Create key pair

