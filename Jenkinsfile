pipeline {
  agent any
  stages{
    stage('compile'){
      steps{
        sh 'javac Hello.java'
          }
    }
    stage('Run'){
      steps{
        sh'java Hello'
          }
    }
  }
}
