Vagrant.configure("2") do |config|
 
 config.vm.define "web" do |bio641|
	bio641.vm.define "bio64_1"
	bio641.vm.box = "hashicorp/bionic64"
	bio641.vm.provider "hyperv"
	bio641.vm.network "public_network"
	bio641.vm.synced_folder ".", "/vagrant", disabled: true
	bio641.vm.provider "hyperv" do |h|
   h.enable_virtualization_extensions = true
	end
	end
 
 config.vm.define "web" do |bio642|
	bio642.vm.define "bio64_2"
	bio642.vm.box = "hashicorp/bionic64"
	bio642.vm.provider "hyperv"
	bio642.vm.network "public_network"
	bio642.vm.synced_folder ".", "/vagrant", disabled: true
	bio642.vm.provider "hyperv" do |h|
   h.enable_virtualization_extensions = true
	end
	end
 
end
