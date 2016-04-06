# Simple Document
A few lines to create a simple document:
```java
final DocumentFactoryManager manager = new DocumentFactoryManager(
		Logger.getAnonymousLogger());
final SpreadsheetDocumentFactory factory = manager
		.getFactory("ods.odfdom.OdsOdfdomDocumentFactory");
final SpreadsheetDocumentWriter documentWriter = factory.create();
final SpreadsheetWriter newSheet = documentWriter
		.addSheet("first_sheet");
newSheet.setText(0, 0, "First text");
documentWriter.saveAs(factory.createNewFile(System.getProperty("java.io.tmpdir"), "createsimpledocument"));
```
# Without the DocumentFactoryManager
A few lines to create a simple document:
```java
final SpreadsheetDocumentFactory factory = OdsOdfdomDocumentFactory.create(Logger.getAnonymousLogger());
final SpreadsheetDocumentWriter documentWriter = factory.create();
final SpreadsheetWriter newSheet = documentWriter
		.addSheet("first_sheet");
newSheet.setText(0, 0, "First text");
documentWriter.saveAs(factory.createNewFile(System.getProperty("java.io.tmpdir"), "createsimpledocument"));
```

# Using a DataWrapper
A DataWrapper may contain any kind of data (an Iterable<CSVRecord> from commons CSV, a ResultSet, anything). You can write a DataWrapper contents on a spreadsheet with the ```writeDataFrom``` method:
```java
sheet.writeDataFrom(0, 0, myDataWrapper);
```

Look at the full example below:
## A DataWrapper implementation
Here is a dummy example of implementation of DataWrapper: it stores an array of objects, and has the ability to write, on one row, the string representation, the class name and the hash code: 
```java
public class DataWrapperImplementation implements DataWrapper {
	private final Object[] objects;

	public DataWrapperImplementation(final Object... objects) {
		this.objects = objects;
	}

	@Override
	public boolean writeDataTo(final SpreadsheetWriter writer, final int r,
			final int c) {
		for (int i = 0; i < this.objects.length; i++) {
			writer.setText(r + i, c, this.objects[i].toString());
			writer.setText(r + i, c + 1, this.objects[i].getClass()
					.getName());
			writer.setInteger(r + i, c + 2, this.objects[i].hashCode());
		}
		return true;
	}
} 
```

## The code that writes data contains in a DataWrapper on a spreadsheet
Now we create a wrapper:
```java
final DataWrapper wrapper = new DataWrapperImplementation(
		Integer.valueOf(1), Double.valueOf(2.0), "3", Arrays.asList(4, 5, 6));
```

To write the wrapper, the code is almost the same a the simple example above:
```java
// create a SpreadsheetWriter newSheet as above
// add a head
newSheet.setText(0, 0, "toString()");
newSheet.setText(0, 1, "getClass().getName()");
newSheet.setText(0, 2, "hashCode()");
// write the objects
newSheet.writeDataFrom(1, 0, wrapper);
documentWriter.saveAs(factory.createNewFile(System.getProperty("java.io.tmpdir"), "wrapperexample"));
```

