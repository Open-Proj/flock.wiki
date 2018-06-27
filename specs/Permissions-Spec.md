# Permission Spec
User privileges.

# Table Of Contents
- [Overview](#overview)

# Overview
Flock uses role based authentication control.  

[Casbin](http://casbin.org/) or [Ladon](https://github.com/ory/ladon) will be 
used to perform this task.  

Roles contain a group of policies. Policies allow or deny specific actions. 
When assigned a role has a subject. The policies that make up a role apply to 
a role's subject.
