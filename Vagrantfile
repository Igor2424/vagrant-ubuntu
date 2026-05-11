Vagrant.configure("2") do |config|

  config.vm.box = "ubuntu/focal64"

  config.vm.hostname = "ubuntu-vagrant"

  config.vm.network "public_network"

  config.vm.synced_folder "./shared", "/home/vagrant/shared"

  config.vm.provider "virtualbox" do |vb|
    vb.name = "ubuntu-vagrant"
    vb.memory = "1024"
    vb.cpus = 1
  end

end
