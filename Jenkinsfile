pipeline {
    agent any
    
    stages {
        stage('build') {
            steps {
                sh ' sudo rm -rf /var/www/html/*  /var/www/html/.git'
                sh 'sudo yum install httpd'
                sh 'sudo systemctl start httpd'
                sh 'sudo git clone https://github.com/ashwindevop/myweb1may.git /var/www/html'
            }
        }
    }
}
