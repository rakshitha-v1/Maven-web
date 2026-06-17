pipeline{
  agent any
  tools{
    maven 'Maven'
  }
  stages{
    stage('Checkout'){
      steps{
        git 'https://github.com/rakshitha-v1/Maven-web.git'
      }
    }
    stage('Build'){
      steps{
        sh 'mvn clean install'
      }
    }
    stage('Run with Ansible'){
      steps{
        sh 'ansible-playbook deploy.yml'
      }
    }
  }
}
