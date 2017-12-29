# Factory Design Pattern / Factory Method Design Pattern

### Imagine a scenario where there are multiple class implementing a common interface. 
a) To create an object via constructor requires a lots of parameter.
b) The client will need to know the individual class name and their implementation.
c) Creation of object is far complex.

Instead, create a factory having static method (possibly) that could return an interface type. Of course it will return the concrete object but the method signature will not be shown.

One of the choice could be an abstract class having static method. Often, we don't instantiate factory and due to this we make method as static and class as abstract.

### Skeleton : 

public abstract class DownloadFactory {

public static final Integer EXECL = 0;
public static final Integer PDF = 1;
public static final Integer TEXT = 2;

public static OutputI getOutput(Integer downloadType){

Switch(downloadType){

case DownloadFactory.EXECL:
return new DownloadExcel();

case DownloadFactory.PDF:
return new DownloadPDF();

case DownloadFactory.TEXT:
return new DownloadText();

}
}

}

### Refer : https://www.youtube.com/watch?v=TBAKKulJTJ4&list=PLtTVgBdymZBjtal6O9bw1esdLFiF73hdz&index=17
 