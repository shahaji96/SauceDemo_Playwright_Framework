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

    options {
        skipDefaultCheckout(true)
    }

    stages {
        stage('Checkout') {
            steps {
                deleteDir()
                git branch: params.Branch,
                    url: 'https://github.com/shahaji96/SauceDemo_Playwright_Framework.git'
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
            script {
                try {
                    archiveArtifacts(
                        artifacts: 'playwright-report/**, reports/**, test-results/**, logs/**',
                        allowEmptyArchive: true
                    )

                    if (fileExists('reports/allure-results')) {
                        allure(
                            includeProperties: false,
                            jdk: '',
                            results: [[path: 'reports/allure-results']]
                        )
                    } else {
                        echo 'Allure results were not generated; skipping Allure report publishing.'
                    }
                } finally {
                    try {
                        emailext(
                            to: 'shahaji315@gmail.com',
                            subject: "Playwright ${currentBuild.currentResult}: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                            mimeType: 'text/html',
                            body: """
                                <p>Playwright pipeline completed with status: <b>${currentBuild.currentResult}</b>.</p>
                                <p><b>Job:</b> ${env.JOB_NAME}<br>
                                <b>Build:</b> #${env.BUILD_NUMBER}<br>
                                <b>Branch:</b> ${params.Branch}<br>
                                <b>Browser:</b> ${params.Browser}<br>
                                <b>Suite:</b> ${params.Suite}</p>
                                <p><a href="${env.BUILD_URL}">Open Jenkins build</a></p>
                                <p><a href="${env.BUILD_URL}allure/">Open Allure report</a></p>
                                <p><a href="${env.BUILD_URL}artifact/playwright-report/index.html">Open Playwright HTML report</a></p>
                            """
                        )
                    } catch (Exception emailError) {
                        echo "Email notification failed: ${emailError.message}. Check the Jenkins Email Extension SMTP configuration."
                    }
                }
            }
        }
    }
}