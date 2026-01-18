pipeline {
    agent any
    parameters {
        string(name: "BRANCH_NAME", defaultValue: "file/dev", description: "Specify the branch name to deploy")
    }
    stages {
        stage("Git checkout") {
            steps {
                script {
                    // Checkout the specified branch
                    def branchName = params.BRANCH_NAME
                    checkout([$class: 'GitSCM', branches: [[name: branchName]], userRemoteConfigs: [[url: 'https://github.com/RAJAN9/boxfuse-sample-java-war-hello.git']]])
                }
            }
        }
        stage("Testing") {
            steps {
                echo "Test runs"
            }
        }
        stage("Build") {
            steps {
                sh "mvn clean package"
                sh "cp target/test-1.0.0-SNAPSHOT target/jsp-servlet-ecommerce-website.war"
            }
        }
        stage("Deploy to Dev") {
            when {
                expression { params.BRANCH_NAME == 'file/dev' }
            }
            steps {
                echo "Deploying to Dev environment..."
                // Example deploy command:
                // sh "scp target/jsp-servlet-ecommerce-website.war  ubuntu@<EC2_PUBLIC_IP>:/home/ubuntu/apache-tomcat-9.0.113/webapps/  "
            }
        }
        stage("Deploy to QA") {
            when {
                expression { params.BRANCH_NAME == 'file/qa' }
            }
            steps {
                echo "Deploying to QA environment..."
                // sh "scp target/jsp-servlet-ecommerce-website.war ec2-user@<EC2_PUBLIC_IP>:/home/ubuntu/apache-tomcat-9.0.113/webapps/"
            }
        }
        stage("Deploy to Prod") {
            when {
                expression { params.BRANCH_NAME == 'file/prod' }
            }
            steps {
                input message: "Deploy to Production?", ok: "Deploy"
                echo "Deploying to Production environment..."
                // sh "scp target/jsp-servlet-ecommerce-website.war ec2-user@<EC2_PUBLIC_IP>:/home/ubuntu/apache-tomcat-9.0.113/webapps/"
            }
        }
    }
    post {
        success {
            echo "Pipeline completed successfully!"
        }
        failure {
            echo "Pipeline failed. Check logs."
        }
    }
}
