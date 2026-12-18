  Vagrant.configure("2") do |config|

    config.vm.box = "oraclelinux/10"
  config.vm.box_url = "https://oracle.github.io/vagrant-projects/boxes/oraclelinux/10.json"

    config.vm.provider "virtualbox" do |vb|
        vb.memory = 1024
        vb.cpus = 1
    end

    config.vm.synced_folder ".", "/vagrant", disabled: true

    config.vm.define "uppg2nfsserv" do |s|
        s.vm.hostname = "uppg2nfsserv"
        s.vm.network "private_network", ip: "192.168.56.80"
        s.vm.provider "virtualbox" do |vb|
            vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
        end
    end

        config.vm.define "uppg2client1" do |s|
        s.vm.hostname = "uppg2client1"
        s.vm.network "private_network", ip: "192.168.56.81"
        s.vm.provider "virtualbox" do |vb|
            vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
        end
    end

        config.vm.define "uppg2client2" do |s|
        s.vm.hostname = "uppg2client2"
        s.vm.network "private_network", ip: "192.168.56.82"
        s.vm.provider "virtualbox" do |vb|
            vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
        end
    end
    
end 
