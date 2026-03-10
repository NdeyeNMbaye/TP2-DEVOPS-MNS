# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|

  # ============================================================
  # VM srv-db : Serveur PostgreSQL
  # IP : 192.168.56.10
  # ============================================================
  config.vm.define "srv-db" do |db|
    db.vm.box = "ubuntu/bionic64"
    db.vm.hostname = "srv-db"
    db.vm.network "private_network", ip: "192.168.56.10"

    db.vm.provider "virtualbox" do |vb|
      vb.name = "srv-db"
      vb.memory = 1024
      vb.cpus = 1
    end

    db.vm.provision "shell", inline: <<-SHELL
      echo "========================================"
      echo " Installation PostgreSQL sur srv-db"
      echo "========================================"
      sudo apt update -y
      sudo apt install -y postgresql postgresql-contrib

      sudo systemctl start postgresql
      sudo systemctl enable postgresql

      # Creer utilisateur et base de donnees
      sudo -u postgres psql -c "CREATE USER appuser WITH PASSWORD 'App@123';"
      sudo -u postgres psql -c "CREATE DATABASE schooldb OWNER appuser;"
      sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE schooldb TO appuser;"

      # Autoriser les connexions distantes dans postgresql.conf
      sudo sed -i "s/#listen_addresses = 'localhost'/listen_addresses = '*'/" /etc/postgresql/10/main/postgresql.conf
      sudo sed -i "s/listen_addresses = 'localhost'/listen_addresses = '*'/" /etc/postgresql/10/main/postgresql.conf

      # Autoriser les connexions depuis le reseau prive dans pg_hba.conf
      echo "host    all             all             0.0.0.0/0               md5" | sudo tee -a /etc/postgresql/10/main/pg_hba.conf

      sudo systemctl restart postgresql@10-main

      echo "========================================"
      echo " Verification PostgreSQL"
      echo "========================================"
      sudo netstat -tlnp | grep 5432
      sudo -u postgres psql -c "\l"

      echo "========================================"
      echo " PostgreSQL pret !"
      echo " Base         : schooldb"
      echo " Utilisateur  : appuser"
      echo " Mot de passe : App@123"
      echo " IP           : 192.168.56.10:5432"
      echo "========================================"
    SHELL
  end

  # ============================================================
  # VM srv-app : Serveur Tomcat + Application Spring Boot
  # IP : 192.168.56.11
  # ============================================================
  config.vm.define "srv-app" do |app|
    app.vm.box = "ubuntu/bionic64"
    app.vm.hostname = "srv-app"
    app.vm.network "private_network", ip: "192.168.56.11"
    app.vm.network "forwarded_port", guest: 8080, host: 8082

    app.vm.provider "virtualbox" do |vb|
      vb.name = "srv-app"
      vb.memory = 2048
      vb.cpus = 2
    end

    app.vm.provision "shell", inline: <<-SHELL
      echo "========================================"
      echo " Mise a jour du systeme"
      echo "========================================"
      sudo apt update -y

      echo "========================================"
      echo " Installation JDK 8, 11, 17"
      echo "========================================"
      sudo apt install -y openjdk-8-jdk openjdk-11-jdk openjdk-17-jdk wget git unzip netcat

      # Java 17 par defaut
      sudo update-alternatives --set java /usr/lib/jvm/java-17-openjdk-amd64/bin/java
      export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
      echo "export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64" >> /home/vagrant/.bashrc

      echo "========================================"
      echo " Installation Maven 3.9"
      echo "========================================"
      cd /tmp
      wget -q https://archive.apache.org/dist/maven/maven-3/3.9.4/binaries/apache-maven-3.9.4-bin.tar.gz
      sudo tar xzf apache-maven-3.9.4-bin.tar.gz -C /opt
      sudo ln -s /opt/apache-maven-3.9.4 /opt/maven
      export M2_HOME=/opt/maven
      export PATH=/opt/maven/bin:$PATH
      echo "export M2_HOME=/opt/maven" >> /home/vagrant/.bashrc
      echo "export PATH=/opt/maven/bin:$PATH" >> /home/vagrant/.bashrc

      echo "========================================"
      echo " Installation Tomcat 9"
      echo "========================================"
      sudo useradd -m -U -d /opt/tomcat -s /bin/false tomcat
      cd /tmp
      wget -q https://archive.apache.org/dist/tomcat/tomcat-9/v9.0.82/bin/apache-tomcat-9.0.82.tar.gz
      sudo mkdir -p /opt/tomcat
      sudo tar xzf apache-tomcat-9.0.82.tar.gz -C /opt/tomcat --strip-components=1
      sudo chown -R tomcat: /opt/tomcat
      sudo sh -c 'chmod +x /opt/tomcat/bin/*.sh'

      sudo bash -c 'cat > /etc/systemd/system/tomcat.service << EOF
[Unit]
Description=Apache Tomcat 9
After=network.target

[Service]
Type=forking
User=tomcat
Group=tomcat
Environment="JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64"
Environment="CATALINA_PID=/opt/tomcat/temp/tomcat.pid"
Environment="CATALINA_HOME=/opt/tomcat"
Environment="CATALINA_BASE=/opt/tomcat"
Environment="CATALINA_OPTS=-Xms512M -Xmx1024M -server -XX:+UseParallelGC"

ExecStart=/opt/tomcat/bin/catalina.sh start
ExecStop=/opt/tomcat/bin/catalina.sh stop

[Install]
WantedBy=multi-user.target
EOF'

      sudo systemctl daemon-reload
      sudo systemctl enable tomcat

      echo "========================================"
      echo " Attente que srv-db soit pret"
      echo "========================================"
      for i in $(seq 1 30); do
        if nc -z 192.168.56.10 5432; then
          echo "srv-db est pret !"
          break
        fi
        echo "Attente srv-db... ($i/30)"
        sleep 5
      done

      echo "========================================"
      echo " Clonage du projet depuis GitHub"
      echo "========================================"
      cd /home/vagrant
      git clone https://github.com/NdeyeNMbaye/ExamJavaM1GL.git app
      chown -R vagrant:vagrant /home/vagrant/app

      echo "========================================"
      echo " Configuration application.properties"
      echo "========================================"
      APP_PROPS=$(find /home/vagrant/app -name "application.properties" | head -1)
      echo "Fichier trouve : $APP_PROPS"

      cat > "$APP_PROPS" << EOF
spring.datasource.url=jdbc:postgresql://192.168.56.10:5432/schooldb
spring.datasource.username=appuser
spring.datasource.password=App@123
spring.datasource.driver-class-name=org.postgresql.Driver
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
server.port=8080
EOF

      echo "--- Contenu application.properties ---"
      cat "$APP_PROPS"

      echo "========================================"
      echo " Compilation Maven"
      echo "========================================"
      cd /home/vagrant/app
      export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
      export PATH=/opt/maven/bin:$PATH
      mvn clean package -DskipTests
      echo "Resultat : $?"
      ls -lh target/

      echo "========================================"
      echo " Deploiement sur Tomcat"
      echo "========================================"
      # Chercher JAR ou WAR
      JAR=$(find /home/vagrant/app/target -name "*.jar" ! -name "*original*" | head -1)
      WAR=$(find /home/vagrant/app/target -name "*.war" | head -1)

      if [ -n "$WAR" ]; then
        sudo cp "$WAR" /opt/tomcat/webapps/app.war
        sudo chown tomcat:tomcat /opt/tomcat/webapps/app.war
        echo "WAR deploye : $(basename $WAR)"
        sudo systemctl start tomcat
      elif [ -n "$JAR" ]; then
        echo "JAR trouve : $(basename $JAR)"
        echo "Lancement direct du JAR Spring Boot..."
        sudo bash -c "cat > /etc/systemd/system/springapp.service << EOF
[Unit]
Description=Spring Boot App
After=network.target

[Service]
User=vagrant
ExecStart=/usr/lib/jvm/java-17-openjdk-amd64/bin/java -jar $JAR
SuccessExitStatus=143
Restart=always

[Install]
WantedBy=multi-user.target
EOF"
        sudo systemctl daemon-reload
        sudo systemctl start springapp
        sudo systemctl enable springapp
        echo "Application Spring Boot lancee sur le port 8080"
      fi

      sleep 10

      echo "========================================"
      echo " Provisionnement termine !"
      echo " App (JAR) : http://192.168.56.11:8080"
      echo " Windows   : http://localhost:8082"
      echo "========================================"
    SHELL
  end

end