dmz zone - 10.20.1.0/24

app zone - 10.20.2.0/24

db zone - 10.20.3.0/24

user net - 10.20.4.0/24

mgmt zone - 10.20.5.0/24

* AD in mgmt zone
  * 10.20.5.1
  * 10.20.5.2
* Foreman in mgmt zone
  * 10.20.5.3
  * 10.20.5.4
* puppet master in mgmt zone
  * 10.20.5.5
  * 10.20.5.6

* compile masters in 
  * dmz
    * 10.20.1.201
    * 10.20.1.202
  * app
    * 10.20.2.201
    * 10.20.2.202
  * db zone
    * 10.20.3.201
    * 10.20.3.202
  * user net
    * 10.20.4.201
    * 10.20.4.202
  * mgmt net
    * 10.20.5.201
    * 10.20.5.202