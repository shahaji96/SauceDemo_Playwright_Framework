pipeline {
    agent any

    parameters {
        choice(
            name: 'Browser',
            choices: ['All', 'chromium', 'Firefox', 'webKit'],
            description: 'Select the browser project to run'
        )

        choice(
            name: 'Suite',
            choices: ['All', 'Smoke', 'Regression'],
            description: 'Select the test suite to run'
        )

        choice(
            name: 'Branch',
            choices: ['master', 'Test'],
            description: 'Select the Git branch to test'
        )

        choice(
            name: 'Headless',
            choices: ['True', 'False'],
            description: 'Run the browser in headless mode'
        )
    }

    environment {
        CI = 'true'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: params.Branch,
                    url: 'https://github.com/prajyoturkude16-sudo/PlaywrightFramework__13_Oct.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm ci'
                bat 'npx playwright install'
            }
        }

        stage('Run Playwright Tests') {
            steps {
                script {
                    def testArgs = []

                    // Select Test Suite
                    if (params.Suite == 'Smoke') {
                        testArgs.add('--grep @smoke')
                    } 
                    else if (params.Suite == 'Regression') {
                        testArgs.add('--grep @regression')
                    }

                    // Select Browser
                    if (params.Browser != 'All') {
                        testArgs.add("--project=${params.Browser.toLowerCase()}")
                    }

                    // Set Headless Mode
                    def headlessValue = params.Headless.toLowerCase()

                    withEnv(["HEADLESS=${headlessValue}"]) {
                        bat 'npm run clean'

                        bat "npx playwright test ${testArgs.join(' ')}"
                    }
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts(
                artifacts: 'reports/**, test-results/**, logs/**',
                allowEmptyArchive: true
            )
        }
    }
}