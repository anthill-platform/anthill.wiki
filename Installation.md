Along with actual services, a few components are required. Configuring them might be quite challenging, so using Puppet in recommended:

1. **Nginx** as a reverse proxy and a load balancer
2. **MySQL 5.7** database for primary content storage
3. **Redis** for fast key/value
4. **RabbitMQ** for internal communication across services
5. **Supervisor** to roll actual services
6. **Python 2.7** with bunch of packages
7. Bunch of debian packages itself

All of those will be installed automatically using Puppet.

# <img src="https://cloud.githubusercontent.com/assets/1666014/19417829/4a39d7e6-93bf-11e6-89ca-f93d6103b068.png" width="128">
Puppet can handle all of these dependencies for you. Is you don't know what Puppet is, please follow [here](https://puppet.com/product/how-puppet-works). 

For mode detailed steps (if would be necessary) please see [this article](https://www.digitalocean.com/community/tutorials/how-to-install-puppet-4-in-a-master-agent-setup-on-ubuntu-14-04).

## 1. Install Debian
Setup Debian 8 operating system on the target machine with SSH server running. Currently, Puppet configuration supports only Debian 8. This tutorial assumes that you have apt updated and working with root privilages.
## 2. (Optional) SSH keys
Upload your public SSH key to target machine so login would go faster: 
```
cat ~/.ssh/id_rsa.pub | ssh <username>@<hostname> "mkdir -p ~/.ssh && cat >>  ~/.ssh/authorized_keys"
```
If you haven't generated your keys yet, do `ssh-keygen`.
## 3. Add puppet `deb` package to the apt
```
cd ~ && wget https://apt.puppetlabs.com/puppetlabs-release-pc1-jessie.deb
dpkg -i puppetlabs-release-pc1-jessie.deb
apt-get update
```
## 4. Install puppet
Puppet is primarily made of two components: `Puppet Server` and `Puppet Agent`. Puppet Server is used to hold configurations (like database, nginx). Puppet Agent actually applies these configurations (like installs database or nginx using Puppet Server configuration).

Practically, a system have one Puppet Server node, and many Puppet Agent nodes, so once applied on the Server, all Agents will install those configurations on machines they running. A minimal setup is to have both Puppet Server and Puppet Agent on a same machine. 

Even more minimal installation is to have a Puppet Agent only. In that case configurations are not requested from Puppet Server, but loaded from a file located on a machine Puppet Agent running on (that limits scalability to one node through).
 
This will install both puppet Server and Agent:
```
apt-get -y install puppetserver
```
By default, Puppet Server is configured to use 2 GB of RAM. You should customize this setting based on how much free memory your master server has.
First, edit the `/etc/default/puppetserver` file:
```
nano /etc/default/puppetserver
```
Then find the JAVA_ARGS line, and use the -Xms and -Xmx parameters to set the memory allocation. For example, if you want to use 3 GB of memory, the line should look like this:
```
JAVA_ARGS="-Xms3g -Xmx3g"
```
## 5. Configure the Puppet Server
```
/etc/init.d/puppetserver start
```
Then make sure it's running using this:
```
/etc/init.d/puppetserver status
```
If it's running, run this to make sure puppet starts when the systems boots:
```
/opt/puppetlabs/bin/puppet resource service puppetserver ensure=running enable=true
```
## 6. Configure the Puppet Agent
Puppet Agent need to know where puppet Server is located, and what environment to work on.
```
nano /etc/puppetlabs/puppet/puppet.conf
```
These options are required:
```
[main]
environment = dev
server = <hostname>
```
A `<hostname>` here is a Puppet Server location. In a minimal installations, it's a current machine hostname. `environment = dev` means this node is a part of `dev` environment.

## 7. Configure your domain
In order you clients to reach your servers, a domain name (like `example.com`) should be bound to this machine's IP address. Simplest way would be to create `A` record for `*.<domain>.com`, for example `*.example.com`. That would make go any of subdomains requests to this machine (like `foo.example.com/test` or `bar.example.com/test`).

## 8. Configure the internal DNS
Service names is required to be configured in order to look them up. Furthermore, these names are split into two groups for security and efficiency reasons. There are two name groups: `external` and `internal`. External is used to reach a service from external source (like `https://login-dev.example.com` and used primarily for the user requests) using real domain name (see step 7), Internal is used for internal communication across services (like `http://login-dev.example.internal`) using internal domain name noone would reach from outside.

In a minimal configuration withoun DNS management, all internal domain names simply attached to `127.0.0.1` using `/etc/hosts` file, so every request would go to the same machine:
```
127.0.0.1       admin-dev.<domain>.internal
127.0.0.1       login-dev.<domain>.internal
127.0.0.1       config-dev.<domain>.internal
127.0.0.1       discovery-dev.<domain>.internal
127.0.0.1       dlc-dev.<domain>.internal
127.0.0.1       environment.<domain>.internal
127.0.0.1       event-dev.<domain>.internal
127.0.0.1       leaderboard-dev.<domain>.internal
127.0.0.1       message-dev.<domain>.internal
127.0.0.1       profile-dev.<domain>.internal
127.0.0.1       promo-dev.<domain>.internal
127.0.0.1       social-dev.<domain>.internal
127.0.0.1       store-dev.<domain>.internal
127.0.0.1       game-dev.<domain>.internal
127.0.0.1       game-ctl-dev.<domain>.internal
127.0.0.1       exec-dev.<domain>.internal
...
127.0.0.1       <serviceid>-<environment>.<domain>.internal
```
Just replace `<domain>` with your internal domain name (for example company name).
## 9. Pull the source
Simplest way would be to create folder `/opt/<company>/<environment>/<version>` and pull git sources there.
For example,
```
mkdir /opt/example/dev/0.1
cd /opt/example/dev
git clone https://github.com/anthill-services/anthill.git 0.1
cd /opt/example/dev/0.1
git submodule init
git submodule update
```
This will have services source installed onto your machine.
## 10. Pull the puppet module onto Puppet Master node
Puppet server modules are stored in folder `/etc/puppetlabs/code` folder.
You can place them in `/etc/puppetlabs/code/modules` folder you would lake to keep same puppet modules for all environments, or in `/etc/puppetlabs/code/environments/<environment>/modules` folder to have different anthill modules for different environment.
Simplest way would be a first option:
```
cd /etc/puppetlabs
git clone https://github.com/anthill-services/puppet-antill code
cd /etc/puppetlabs/code
git submodule init
git submodule update
```
This will clone puppet modules required to run services into `/etc/puppetlabs/code` folder (along with a bunch of external ones, like `mysql` or `redis`).
## 11. Configure the dev environment
Now you have the modules, but Pupped doesn't know how to use them. [Roles / Profiles](https://puppet.com/presentations/designing-puppet-rolesprofiles-pattern) pattern is a modern way to separate puppet modules from configurating them.

Create a module called `role` using [this template archive](https://github.com/anthill-services/anthill/files/534926/environments.zip). Decompress it into folder `/etc/puppetlabs/code` so it would have such structure:
```
/etc/puppetlabs/code/environments/dev/modules/role
    /files
        /keys
    /manifests
       /init.pp
    /metadata.json
```
Then, pretty much all configuration is done in file `role/manifests/init.pp`. Please change the configurations as you want. For example, you might want to change domain names, directories and tune some services.

**Please change default passwords** for services like MySQL, supervisor, RabbitMQ and others.
## 12. Generate keys
Anthill services use asymmetric cryptography to authenticate users. To do so, an encrypted private/public key pair should be generated. 

In order to achieve that, please generate two complex passwords: A (`private_key_passphrase`) and B (`application_keys_passphrase`).

Then edit the `modules/role/manifests/init.pp` file and change this section:
```
class { '::anthill::keys':
  master_keys_location => 'role/keys',
  private_key_passphrase => '<password A>',
  application_keys_passphrase => '<password B>'
}
```
Then generate actual keys:
```
cd /etc/puppetlabs/code/environments/dev/modules/role/files/keys
openssl genrsa -des3 -out anthill.pem 512
```

You will be asked for a passphrase, copy/paste the password A here. This passphrase is used to encrypt the private key, so it can't be used without passphrase once stolen. Then extract the public key:
```
openssl rsa -in anthill.pem -outform PEM -pubout -out anthill.pub
```
Using the same password.

Please see [this page](https://github.com/anthill-services/anthill/wiki/Generating-keys#its-all-about-security) for more information about how it works.
## 13. Fire the Puppet
To install actual software, run the following command
```
/opt/puppetlabs/puppet/bin/puppet agent --test
```
If you have both Server and Agent set up, or this one:
```
cd /etc/puppetlabs/code/environments/dev/manifests
/opt/puppetlabs/puppet/bin/puppet apply site.pp --environment dev
```
If you have Agent installation only.

This will take a while (around 20 minutes), and if everything goes fine, you will have such things configured:
* mysql-server 5.7 installed and configured 
* created databases for each service along with database accounts
* nginx installed and configured to reverse-proxy each service at a different location
* nginx vhost record is created for each service
* rabbitmq installed and configured
* redis installed and configured
* supervisor installed and configured
* each service is registered in supervisor as a program that can be turned on or off

## 14. Final configuration
At the this point only few configurations left. Everything should be up and running, except services don't know where each other of them are located. There's is a tool inside `admin` service called `terminal` to do that:
```
cd /opt/anthill/dev/0.1/admin
```
Terminal tool is a python script, and enter to the virtualenv is requred to run it:
```
source /opt/venv/dev/bin/activate
```
Basically, we need set up `internal`, `external` and `broker` locations of each service, so the command in the `terminal` tool would go like this:
```
set_discovery <serviceid> internal=http://<serviceid>-dev.<internal domain> external=http://<serviceid>-dev.<external domain> broker=amqp://anthill:anthill@127.0.0.1:5672/dev
```
This tool can execute few commands in a row from a file (what we want to do), so let do that first. Edit the file called `setup.txt`:
```
set_discovery discovery internal=http://discovery-dev.<domain>.internal external=http://discovery-dev.<domain> broker=amqp://anthill:anthill@127.0.0.1:5672/dev
set_discovery login internal=http://login-dev.<domain>.internal external=http://login-dev.<domain> broker=amqp://anthill:anthill@127.0.0.1:5672/dev
set_discovery admin internal=http://admin-dev.<domain>.internal external=http://admin-dev.<domain> broker=amqp://anthill:anthill@127.0.0.1:5672/dev
set_discovery social internal=http://social-dev.<domain>.internal external=http://social-dev.<domain> broker=amqp://anthill:anthill@127.0.0.1:5672/dev
set_discovery profile internal=http://profile-dev.<domain>.internal external=http://profile-dev.<domain> broker=amqp://anthill:anthill@127.0.0.1:5672/dev
set_discovery environment internal=http://environment.<domain>.internal external=http://environment.<domain> broker=amqp://anthill:anthill@127.0.0.1:5672/dev
set_discovery game internal=http://game-dev.<domain>.internal external=http://game-dev.<domain> broker=amqp://anthill:anthill@127.0.0.1:5672/dev
set_discovery game-ctl internal=http://game-ctl-dev.<domain>.internal broker=amqp://anthill:anthill@127.0.0.1:5672/dev
set_discovery event internal=http://event-dev.<domain>.internal external=http://event-dev.<domain> broker=amqp://anthill:anthill@127.0.0.1:5672/dev
set_discovery leaderboard internal=http://leaderboard-dev.<domain>.internal external=http://leaderboard-dev.<domain> broker=amqp://anthill:anthill@127.0.0.1:5672/dev
set_discovery config internal=http://config-dev.<domain>.internal external=http://config-dev.<domain> broker=amqp://anthill:anthill@127.0.0.1:5672/dev
set_discovery dlc internal=http://dlc-dev.<domain>.internal external=http://dlc-dev.<domain> broker=amqp://anthill:anthill@127.0.0.1:5672/dev
set_discovery store internal=http://store-dev.<domain>.internal external=http://store-dev.<domain> broker=amqp://anthill:anthill@127.0.0.1:5672/dev
set_discovery promo internal=http://promo-dev.<domain>.internal external=http://promo-dev.<domain> broker=amqp://anthill:anthill@127.0.0.1:5672/dev
set_discovery promo internal=http://exec-dev.<domain>.internal external=http://exec-dev.<domain> broker=amqp://anthill:anthill@127.0.0.1:5672/dev
```
Replace `<domain>` with your domain name. These commands will set locations of such services like `discovery` itself, `login`, `admin`, `environment` and others.

Then run this command to apply the file above:
```
./terminal.sh --file="setup.txt" --discovery_service=http://discovery-dev.<domain>.internal
```
So you basically telling "run this file, and discovery service is located here just in case". If the file cannot be run, give it execute rights (`chmod +x terminal.sh`)
## 15. Done
* Reboot the system. From that point you should have a fully configured service running on one machine.
* Open `http://admin-dev.<external domain>/` in your browser.
* Login using username `root` and password `anthill`.