### Client

* Rename *Driver classes to align with module rename
* Restructure model objects into specific view-model objects
* How much of the client implementation could be built with Microbrowser annotations?
* Add driver tests

### Server

* Add standalone Jetty runner
* Replace FakeContactDao with JDBC implementation
* Replace hardcoded URLs in views with resource links
* Migrate to Spring Boot
* Extract user and contact microservices and repurpose server into UI service

### Tests

* Add contact view delete button AT
* Add performance tests

### Config

* Add Vagrant/Docker/Ansible provisioning

### Documentation

* Architecture
