pipeline {
	agent any
	
	stages{
		stage('Checkout'){
			steps{
				checkout scm
			}
		}
		stage('Build'){
			steps{
				echo 'Complling Java Application'
				bat 'javac App.java Application'
			}
		}
		stage('Test'){
			steps{
				echo 'Executing the automated tests'
				bat 'java .cp .AppTest'
		}}
		stage('Run Application'){
			steps{
				echo 'Running the java Application'
				bat 'java .cp .App'
		}}
		
		
	}
post {
	success{
		echo'CI Pipeline completed successfully'
		}
	failure{
		echo'CI pipeline failed'
	}
	}
}
