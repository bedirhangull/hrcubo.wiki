# Serve of hrcubo
Hrcubo is an hr management tool. Hrcubo intends to serve places like Europe and the UK in general. 

## Main Features
* Authorization
* Manage Resumes
* Create a job post then the user can send a resume and the manager will manage them
* Create a team
* Chat for teams ( not group chat just one to one )

## Features
* Authorization with email. Google and apple
1. But for the first version we can develop just with email
2. We estimate that ~10K HR employees will register per month.

***

* The user can manage incoming applications
1. The parameters they can use while managing an application are stage, rating, applied position, and resume (file).
2. Also, users can on the resume update and delete 

***

* User can be a premium user
1. If the user is a Premium user, they can store and manage 50 more resumes.
2. We will implement Stripe or Lemonsqueezy for payment. 
3. Each user will have roles like manager, hr, and admin.

***

* Team
1. Each user will have roles like manager, hr, and admin.
2. User can send an invite to join the team
3. Just the manager and admin can send an invite
4. Each user can see all resumes. Also can delete update and add.

***

## CAP
* Hrcubo can store the CVs and information of people who apply for job postings within the CV bank.
1. It is critical for the stored CVs to be durable.
2. ~1M CV will stored per month information of who applies for job postings 
3. The consistency level of the CVs may be low but they must be durable.

* Invite to join the team
1. When an invite is sent for the team, consistency and durability may be low, and this feature is not critically important for Hrcubo.

***

## Store







