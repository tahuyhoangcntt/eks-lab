pipeline {
  agent any
  triggers { pollSCM('H/2 * * * *') }
  environment {
    HOME = '/root'
    REG  = '804047848576.dkr.ecr.ap-south-1.amazonaws.com'
  }
  stages {
    stage('Build va deploy') {
      when {
        anyOf {
          changeset 'web/**'
          triggeredBy 'UserIdCause'
        }
      }
      steps {
        sh '''
          aws ecr get-login-password --region ap-south-1 | docker login -u AWS --password-stdin $REG
          docker build --platform linux/amd64 -t $REG/landing-web:$BUILD_NUMBER web
          docker push $REG/landing-web:$BUILD_NUMBER
        '''
        withCredentials([usernamePassword(credentialsId: 'github-token', usernameVariable: 'GU', passwordVariable: 'GT')]) {
          sh '''
            sed -i "s|landing-web:.*|landing-web:$BUILD_NUMBER|" app/landing-web.yaml
            git config user.name jenkins
            git config user.email jenkins@lab.local
            git commit -am "deploy landing-web:$BUILD_NUMBER"
            git -c credential.helper='!f() { echo username=$GU; echo password=$GT; }; f' push origin HEAD:main
          '''
        }
      }
    }
  }
}
