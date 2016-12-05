# Welcome to the COA- wiki!

First day memorization:
 openstack project create --domain domainx --description "company1" company1
openstack project set --description "for company 1" company1
openstack project delete 6c26ebe24ab3491795b3dbce22ba44fb
openstack project show company1 //show company1 named project's tenant

openstack user create --domain domainx --password yes --email jojo@email.com jojo
openstack user set --email jojo@email.com jojo
openstack user list

openstack group create --domain domainx mygroup
openstack group add user mygroup jojo

openstack service create --region RegionOne --name myService --description "for myService1" myService

openstack domain list 123ee25f88184ba88b3e4d07833c39a9

export OS_AUTH_URL="http://192.168.100.120:5000/v3"
export OS_IDENTITY_API_VERSION="3"
