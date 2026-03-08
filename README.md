<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Cloud Security with AWS IAM

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-security-iam)

**Author:** asif naeem  
**Email:** asifnaim0123@gmail.com

---

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-security-iam_1c864649)

---

## Introducing Today's Project!

### Project overview

In this project, I will demonstrate using AWS IAM service who is authenticated and who is authorized to our AWS account. I'm doing this project to learn about cloud security with AWS IAM.

### Tools and concepts

Services I used were EC2, IAM sersvices. Key concepts I learnt include user group, policy, tag resources, policy simulator.

### Project reflection

This project took me approximately one hour.

---

## Tags

### What I did in this step

In this step, I will launch two Amazon EC2 instances computing power.

### Understanding tags

Tags are like labels that we can use to name/lebel the resources of AWS, so that it can be easier to group a certain type of resources together. In this case we are creating a tag name 'Env' whose value can be dev or prod based on the type of resources we are assigning.

### My tag configuration

The tag I’ve used on my EC2 instances is called Env. The value I’ve assigned for my instances are dev & prod

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-security-iam_2e0e5a5d)

---

## IAM Policies

### What I did in this step

In this step, I will create an IAM policy that gives access to the development instance.

### Understanding IAM policies

IAM Policies are like rules defining who can do what, it is like assiging permission to IAM users.

### The policy I set up

For this project, I’ve set up a policy using JSON.

### Policy effect

I’ve created a policy that allows start, stop actions and restricts any creating/deleting tags on the resources tagged as develoment.

### Understanding Effect, Action, and Resource

The Effect means allow/deny the following actions.
Action means that the user could possibly execute on the resources.
And Resource attributes of a JSON policy means which resources are applied the actions with allowance/restriction. 

---

## My JSON Policy

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-security-iam_1c864649)

---

## Account Alias

### What I did in this step

In this step, I will simplify user login to our AWS account using an account alias.

### Understanding account aliases

An account alias is a friendly name for our AWS account that we can use instead of our account ID

### Setting up my account alias

Creating an account alias took me 30 seconds. Now, my new AWS console sign-in URL is :
https://asifwork-alias-asifmahbubnaeem.signin.aws.amazon.com/console

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-security-iam_0eb4439b)

---

## IAM Users and User Groups

### What I did in this step

In this step, I will
1. set up a dedicated IAM group for all Asiffwork interns, so we can manage all interns' permission from one place.
2. set up a dedicated IAM user for our new intern, so they have a way to log in.

### Understanding user groups

IAM user groups are collections or folders of IAM users. It allows us to manage permissions for all the users in the group at the same time by attaching policies to the group rather than individual user.

### Attaching policies to user groups

I attached the policy I created to this user group, which means any user of this user group will have the same permission.

### Understanding IAM users

IAM users are persons or computers those can perform actions on the AWS cloud. They have separate username and passwords from the root user and can be configured with limited access to an account's resources.

---

## Logging in as an IAM User

### Sharing sign-in details

The first way is by donwnloading the .csv file that contains the user credentials and the seconds way is: by copying the console sign-in url provided after the user creation.

### Observations from the IAM user dashboard

Once I logged in as my IAM user, I noticed I do not have most of the services access permission that I used to have. This was because this new user does have a limited access permission.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-security-iam_6f2ab446)

---

## Testing IAM Policies

### What I did in this step

In this step, I will 
1. log into AWS using the intern's IAM user
2. test the intern's access to our prod & dev instances.

### Testing policy actions

I tested my JSON IAM policy by stopping the instance.

### Stopping the production instance

When I tried to stop the production instance I got an unauthorized error. This was because I do not have the permission to perform this action on prod server.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-security-iam_0e7a9d6a)

### Stopping the development instance

Next, when I tried to stop the development instance it was successful. This was because I have the permission to perform start & stop the dev server instance.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-security-iam_1811801c)

---

## IAM Policy Simulator

To extend my project, I'm going to use the IAM Policy Simulator to test user access.

### Understanding the IAM Policy Simulator

The IAM Policy Simulator is a special tool that simulates actual actions by a user/user group without affecting the real resources. It's useful for checking if the group policy or user permissions are working as expected or not.

### How I used the simulator

I set up a simulation for deleteTag and stopInstance actions. The results were denied initially. I had to adjust the stopinstance envTag with development as the user group dev is only allowed to start/stop instnce fro dev tagged server.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-security-iam_069d8a621)

---

---
