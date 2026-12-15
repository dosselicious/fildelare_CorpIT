Vagrant.configure("2") do |config|

    config.vm.box = "oraclelinux/10-aarch64"
    config.vm.box_url = "https://oracle.github.io/vagrant-projects/boxes/oraclelinux/10-aarch64.json"
    config.vm.provider "virtualbox" do |vb|
        vb.memory = 1024
        vb.cpus = 1
    end
        config.vm.synced_folder ".", "/vagrant", disabled: true

            config.vm.define "corpit-nfs-iac" do |s|
        s.vm.hostname = "corpit-nfs-iac"
        s.vm.network "private_network", ip: "192.168.56.20"

        s.vm.provider "virtualbox" do |vb|
            vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
        end
    end

    config.vm.define "corpit-client1-iac" do |s|
        s.vm.hostname = "corpit-client1-iac"
        s.vm.network "private_network", ip: "192.168.56.21"
        s.vm.provider "virtualbox" do |vb|
            vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
        end
    end

    config.vm.define "corpit-client2-iac" do |s|
        s.vm.hostname = "corpit-client2-iac"
        s.vm.network "private_network", ip: "192.168.56.22"
        s.vm.provider "virtualbox" do |vb|
            vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
        end
    end
end
