## How to use a synchronized block?

private int myfield;

synchronized(What should go here?){
  myfields = 0;
}

### Do NOT synchronize on null 

private Object myObject = null;

synchronized(myobject){
//Null Pointer Exception
}
