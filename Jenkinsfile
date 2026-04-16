pipeline{
	agent any

tools{
	maven 'Maven'}
	
stages{
	stage('Checkout')
	{steps{git branch: 'master',url: 'https://github.com/Modhak129/Maven-test1.git'}}
	
	stage('Build'){
	steps{ sh 'mvn clean install' }}
	stage('Test'){
	steps
	{ sh 'mvn test' }}
	stage('Run Application')
	{steps
	{ sh 'java -jar target/Maven-test1-1.0-SNAPSHOT.jar' }}
	
	}
	
post{
success{ echo 'Build Sucessful'}
failure{ echo 'Build Failed'}
}
}
