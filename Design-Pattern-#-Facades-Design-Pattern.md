## Facades Design Pattern

Facade pattern hides the complexities of the system and provides an interface to the client using which the client can access the system. This type of design pattern comes under structural pattern as this pattern adds an interface to existing system to hide its complexities.
This pattern involves a single class which provides simplified methods required by client and delegates calls to methods of existing system classes.
Facade pattern hides the complexities of the system and provides an interface to the client using which the client can access the system.

public class FlightBooker{ 
 public ArrayList<Flight> getFlightsFor(Date from, Date to) 
  {      //returns flights available in the particular date range 
 }
}

public class FlightBooker{  
public ArrayList<Flight> getFlightsFor(Date from, Date to)   
{      //returns flights available in the particular date range  
}
}

public class TravelFacade{  
 private HotelBooker hotelBooker;   
 private FlightBooker flightBooker;   

public void getFlightsAndHotels(Date from, Data to)  {         
ArrayList<Flight> flights = flightBooker.getFlightsFor(from, to);         
ArrayList<Hotel> hotels = hotelBooker.getHotelsFor(from, to);         
//process and return   
}
}

Realtime example : 

javax.faces.context.ExternalContext, which internally uses ServletContext, HttpSession, HttpServletRequest, HttpServletResponse, etc.




https://www.youtube.com/watch?v=OAruZGOO4ZE&index=18&list=PLtTVgBdymZBjtal6O9bw1esdLFiF73hdz

