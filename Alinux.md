## git をインストール
   15  git --version
   16  sudo yum update
   17  sudo yum install git

## fish をインストール

    6  sudo yum install ncurses-devel -y
    7  sudo yum install cmake gcc g++ -y
    8  wget https://github.com/fish-shell/fish-shell/releases/download/3.6.1/fish-3.6.1.tar.xz
    9  tar xf fish-3.6.1.tar.xz
   10  cd fish-3.6.1/
   11  mkdir build; cd build
   12  cmake ..
   13  make
   20  sudo make install
   21  fish
   22  cd
   23  history


docker-compose -v
docker -v
sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
sudo curl -L "https://github.com/docker/compose/releases/download/v2.26.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo systemctl enable docker
sudo service docker restart
sudo chgrp docker /var/run/docker.sock
sudo gpasswd -a $(whoami) docker
sudo systemctl start docker
sudo dnf install -y docker
sudo dnf update
cd

usermod --add-subuids 200000-201000 --add-subgids 200000-201000 ec2-user
grep ec2-user /etc/subuid /etc/subgid