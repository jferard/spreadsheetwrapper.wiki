# Quick start
## Requirements
You need to have git, java (1.6 or more) and maven installed.

## Installation
Create a new dir for the source code:

`$> mkdir spreasheetwrapper`

Get a copy of the current code for github:

`$> git clone https://github.com/jferard/spreadsheetwrapper`

Install jars in your repo:

`$> mvn clean install`

## Simple maven project
Go in the parent dir:

`$> cd ..`

Create a new maven project:

```
mvn -B archetype:generate \
  -DarchetypeGroupId=org.apache.maven.archetypes \
  -DgroupId=spreadsheetwrapper.test \
  -DartifactId=swtest
```

A new dir swtest should have been created.

### The POM
Edit swtest/pom.xml and add the following dependencies:

```xml
...
<dependencies>
        <dependency>
                <artifactId>spreadsheetwrapper</artifactId>
                <groupId>com.github.jferard</groupId>
                <version>1.0.1-SNAPSHOT</version>
        </dependency>
        <dependency>
 	        <groupId>org.jopendocument</groupId>
	        <artifactId>jOpenDocument</artifactId>
	        <version>1.2</version>
        </dependency>
       ...
<dependencies>
```

### The main class 
Edit swtest/src/main/java/spreadsheetwrapper/test/App.java and replace its contents by:

```java
package spreadsheetwrapper.test;

import java.io.File;
import java.util.logging.Logger;

import com.github.jferard.spreadsheetwrapper.DocumentFactoryManager;
import com.github.jferard.spreadsheetwrapper.SpreadsheetDocumentFactory;
import com.github.jferard.spreadsheetwrapper.SpreadsheetDocumentWriter;
import com.github.jferard.spreadsheetwrapper.SpreadsheetException;
import com.github.jferard.spreadsheetwrapper.SpreadsheetWriter;

public class App {
	/**
	 * First example. Needs odfdom in path.
	 * 
	 * @throws SpreadsheetException
	 */
	public static void createSimpleDocument() throws SpreadsheetException {
		final DocumentFactoryManager manager = new DocumentFactoryManager(
				Logger.getAnonymousLogger());
		final SpreadsheetDocumentFactory factory = manager
				.getFactory("ods.jopendocument12.OdsJOpenDocumentFactory");
		final SpreadsheetDocumentWriter documentWriter = factory.create();
		final SpreadsheetWriter newSheet = documentWriter
				.addSheet("first_sheet");
		newSheet.setText(0, 0, "First text");
		documentWriter.saveAs(new File("test.ods"));
	}
}
```

### The test class 
Edit swtest/src/testjava/spreadsheetwrapper/test/AppTest.java and insert a new import:

```java
import com.github.jferard.spreadsheetwrapper.SpreadsheetException;
```

Then replace the testApp method contents by:

```java
    /**
     * Rigourous Test :-)
     */
    public void testApp() throws SpreadsheetException
    {
        App.createSimpleDocument();
    }
```

## Run
type:

`$> mvn test`

After a few moments, a new "test.ods" file is created. Open it and look a the contents.