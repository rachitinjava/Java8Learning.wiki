## How to use a synchronized block?

`private int myfield;`

`synchronized(What should go here?){`
  `myfields = 0;`
`}`

### Do NOT synchronize on null 

`private Object myObject = null;`

`synchronized(myobject){`
`// Apna Code`
`// However, it will throw Null Pointer Exception`
`}`

### Do NOT change instance

`private MyObject myObject = new MyObject();`

`synchronized(myObject){`
`myObject = new OtherObject();`
`}`

### Do NOT synchronize on String literals

`private static final String LOCK = "lock"; `

`synchronized(LOCK){`
`// My Code Stuff`
`// The problem is with the scope of the LOCK.`
`}`

### Do NOT synchronize on Autoboxed instances

`private static final Integer LOCK = 0;`

`synchronized(LOCK){`
`//My Code Stuff`
`// The problem is with the scope of the LOCK. `
`}`

### Do NOT synchronize on Reentrant Lock

`final Lock lock = new ReentrantLock();`

`synchronized(lock){`
`// Reentrant Lock is not meant for it...`
`}`

Instead, you can use

`final Lock lock = new ReentrantLock();`

`lock.lock();`
`try{`
`// stuff`
`}`
`finally{`
`lock.unlock();`
`}`

## What should i lock on?

### The field that you are protecting :)

`private final Map map = new HashMap();`

`synchronized(map){`
`// Code Stuff`
`}`

### or we can create an explicit lock object

`private final Object lock = new Object();`

`synchronized(lock){`
`// Code Stuff`
`}`

## Inconsistant Synchronization 

`private final Map map = new HashMap();`

`public void put(String key,String value){`
`_synchronized(map){_`
`_map.put(key,value);_ //Modified under synchronization`
`_}_`
`}`

`public String get(String key){`
`_map.get(key); //Read without synchronization_`
`}`

## TO DO Double Checked locking Synchronization and use of volatile, static inner class

### Racy Single Checks

`public final class String {`
`private int hash;`
`private final char[] value;`

`public int hashCode(){`
`int h = hash;`
`if(h == 0){ // Racy single check`
`//Calculate h from data`
`hash = h;`
`}`
`return h;`
`}`

### TODO Volatile Arrays

