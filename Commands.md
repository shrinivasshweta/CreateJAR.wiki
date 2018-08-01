Step 1:

javac -cp ./src/main/java ./src/main/java/com/stackroute/*.java ./src/main/java/com/stackroute/calculatorpack/**/*.java -d ./out/

Step 2:

jar cvfm Calculate.jar ./src/main/resources/META-INF/MANIFEST.MF -C ./out/ .

Step 3:

java -jar Calculate.jar 