pipeline{
  agent any
  stages{
    stage("clear WS")
    {
        steps{
                 sh 'rm -r *'
                 sh 'rm -r /var/www/html/*'
        }
   
    }
    stage("clone")
    {
      steps{
               sh 'git clone https://gitlab.com/karthiksiva045/my_wedding.git -b master'

       }
 
    }
    stage("deploy")
    {
        steps{
                sh 'mv my_wedding/* /var/www/html/'
   
        }


    }
  }
 
}
