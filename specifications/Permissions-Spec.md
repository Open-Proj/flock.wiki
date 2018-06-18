# Permission Spec
User privileges.

# Table Of Contents
- [Overview](#overview)

# Overview
Flock uses role based authentication control.  

[Casbin](http://casbin.org/) will be used to perform this task.  

Roles contain a group of policies. When assigned a role has a subject. The 
policies that make up a role apply to the role's subject.
