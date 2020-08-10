This page is documenting the steps taken to create and mount EFS on two or more EC2 instances. In our case we are creating a shared EFS between the grading and the student servers, and we are allowing the creation of user folders in the grading server when a user logs in.

# Creating and mounting EFS
- Log in to AWS and go to services-EFS
- Create a new EFS and select the VPC and mount targets (if it will be used across multiple subnets/availability zones)
- Create a new EFS folder in the home directory
- 