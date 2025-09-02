pipeline{
    agent any
    parameters{
        choice(name: 'VERSION', choices: ['1.0', '1.1', '1.2'])
        booleanParam(name: 'executeTest', defaultValue; True)
    }
         stage("test"){
                steps{
                    echo "Testing the application"
                    echo "Executing branch ${BRANCH_NAME}"
                }
            }

         stage{
            stage("build"){
                when{
                    expression{
                        BRANCH_NAME == 'master'
                    }
                }
                steps{
                    echo "Building the application"
                }
            }

         stage("deploy"){
                when{
                    expression{
                        BRANCH_NAME == 'master'
                    }
                }
                steps{
                    echo "Deploying the application ${VERSION}"
                }
            }
        }
}