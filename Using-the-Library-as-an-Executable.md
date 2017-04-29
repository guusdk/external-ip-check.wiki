The jar file is executable. Assuming that a Java Runtime Environment is available on your system, you can execute the application using java.

On your command line, do: `java -jar external-ip-check.jar`. 

When successful, the external IP of your computer will be displayed within moments.

During execution, only the successfully resolved IP address will be written to the "standard" output stream. All other messages, including errors and verbose process information, will be written to the "error" stream. 

Upon successful execution, the exit code of the application will be zero. When an error occurs, a non-zero exit code is used.

