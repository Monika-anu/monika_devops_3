pipeline{
  agent any
  stagesr{
    stage('checkout'){
      steps{
        checkout scm}}
    stage ('build'){
      steps{
        echo 'consolong java application'
        bat'javac app.java AppTest.java'
      }}
    stage ('test')
    {
      steps{
        echo."executing automatest tests'
        bat'java -cp.AppTest'
      }}
    stage('Run Application){
          steps{
            echo 'Running JavaApplication'
            bat 'java-cp.app'
          }}}
          post sucess{
            echo 'CIpipekline complete succecssfully '}
          failure {
            echo 'CI pipeline failed '}}}
     
