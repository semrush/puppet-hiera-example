### What is it
This project is meant to present how Puppet can be improved with Hiera. The project was created by a team of system administrators at SEMrush for demonstration purposes only and is not a full working example that can be used without changes.

### Project description
The project consists of several directories including:
- `profiles`
- `hiera`

Directory `profiles` has three profiles for Puppet, which can be used as entry points for modules:
- `docker.pp` prepares docker module and can install linux kernels if it's needed
- `db/postgresql.pp` is an entry point for the postgresql module and lets you configure the module with more precision
- `db/redis.pp` shows how to work around a known issue with redis and sysctl vm.overcommit_memory parameter using profiles

Directory `hiera` consists of configuration files for project named `kicker`. This is a fictitious project that shows how hierarchy in hiera works and can be used.
This example describes the following environment:
- We have 2 db-servers running PostgreSQL
- 2 servers have role `frontend` and run nginx
- 2 more servers are app servers and run docker with some application

Besides we have a production stage and a development stage. They are identical except for some configuration moments.

Look at the `hierarchy.yaml` file to understand in which order files are searched.

### Summary
The example shows how:
- The hierarchy is built based on facts
- Values in yaml files are overridden based on the hierarchy
- To make configuration code reusable
- To create an architecture of a project
- To use hiera for configuring servers

### More info
Here is an [article](https://habr.com/company/semrush/blog/412587/) on habr.com (in Russian) that fully describes this hierarchy structure
