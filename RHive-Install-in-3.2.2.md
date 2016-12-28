Welcome to the RHive-Installation wiki!

I have successfully installed and loaded RHive in 3.2.2, as promised here is how you will be able to install RHive library package in current RStudio 3.2.2

1.	Sign in AWS Instance, where RStudio is installed as ROOT
2.	Change director to the folder where R is installed
3.	cd R
4.	cd x86_64-redhat-linux-gnu-library
5.	cd 3.2
6.	ls (You should have all available libraries including “rJava” in this folder
7.	wget https://cran.r-project.org/src/contrib/Archive/RHive/RHive_2.0-0.2.tar.gz
8.	ls (you should see RHive_2.0-0.2.tar.gz
9.	Sign in RStudio as Administrator
10.	Left Bottom pane the tab “Packages” should be selected
11.	Click Install
12.	Browse
13.	Scroll Down and you will find RHive_2.0-0.2.tae.gz select it
14.	Open
15.	Install
