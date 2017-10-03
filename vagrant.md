## Vagrantfile の書き方
- ブリッジネットワークを設定する
  - en0 にブリッジする  
config.vm.network :public_network, :bridge => "en0: Ethernet"
  - 固定IPアドレスを割り当てる  
config.vm.network :public_network, :bridge => "en0: Ethernet", :ip => "192.168.1.20"
  - 内部ネットワークに MACアドレスを指定する  
config.vm.network :private_network, virtualbox__intnet: "test_net", :mac => "010203040506"
- メモリー割り当てを設定する  
    ```
    config.vm.provider "virtualbox" do |v|
      v.memory = "2048"
    end
    ```
- Linked Clone を指定する  
    ```
    config.vm.provider "virtualbox" do |v|
      v.linked_clone = true
    end
    ```
