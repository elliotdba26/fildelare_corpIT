Vagrant.configure("2") do |config|
  config.vm.box = "oraclelinux/10"
  config.vm.box_url = "https://oracle.github.io/vagrant-projects/boxes/oraclelinux/10.json"

  config.vm.provider "virtualbox" do |vb|
    vb.memory = 1024
    vb.cpus = 1
  end

  config.vm.synced_folder ".", "/vagrant", disabled: true

  config.vm.define "nfs-server" do |s|
    s.vm.hostname = "nfs-server"
    s.vm.network "private_network", ip: "192.168.56.10"
  end

  config.vm.define "nfs-client1" do |c|
    c.vm.hostname = "nfs-client1"
    c.vm.network "private_network", ip: "192.168.56.11"
  end

  config.vm.define "nfs-client2" do |c|
    c.vm.hostname = "nfs-client2"
    c.vm.network "private_network", ip: "192.168.56.12"
  end
end
