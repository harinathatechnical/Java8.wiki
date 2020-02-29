Imperative style—that what Java has provided us since its inception. In this
style, we tell Java every step of what we want it to do and then we watch it
faithfully exercise those steps. Thatts worked fine, but itts a bit low level.

declaratively—what we want rather than delve into how to do it.

imperative way to find if Chicago is in a collection of given cities—

      for(String city : cities) {
           if(city.equals("Chicago")) {
           found = true;
           break; 
           } 
          }
       System.out.println("Found chicago?:" + found);