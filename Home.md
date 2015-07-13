# Objective
GasShare (or GA$) helps users calculate how much each person should pay for gas money when carpooling or sharing rides.

# Audience
Anyone who drives can use this app, but the primary audience will be young people, since carpooling and sharing rides is very popular among them. They would use the app before, after, or when planning the ride.

# Experience
The user will use this app before, after, or when planning a shared ride. After opening the app, the user will either input the gas mileage or choose from a list of suggested values (based on the car's class). After pressing the "Done" button, the user will either enter the gas price or press a button to go to a map, where they will enter the location of their gas station. Upon returning to the previous screen, they will find the gas price for regular gas. However, they can press the medium or premium buttons to select either of those prices, instead. After pressing the "Done" button, the user will enter a screen where they can press buttons to set the start and end locations of the route using the map screen. Upon returning to the previous screen, they will find the total distance of the route. After pressing the "Done button, the user will find the total price of used gas. They can select the number of passengers to see how much each individual should pay. The user can either quit out of the app at that point or select the "Charge with Venmo" button to open a Venmo log-in page. After logging in, the user can charge the other passengers via Venmo.

# Technical
## External Services
-Google Maps API  
-CoreLocation API  
-Google Geocoding API  
-Google Distance Matrix API  
-MBProgressHUD API  
-SwiftyJSON API  
-Alamofire API  
-Venmo API

# Screens
The first screen will get the gas mileage of the car. The second screen will get the price of gas for the car. Connected to the second screen is the third screen, a map, which allows the user to input the area of their gas station. The fourth screen will get the distance of the route. It is also connected to the third screen to allow the user to input the start and end locations. The fifth screen shows the calculated price for gas used, and it allows the user to input how many people are in the car to display how much each individual should pay. The sixth screen allows the user to charge the other car passengers on Venmo. The user will navigate through the screens using the "Done" and "Back" buttons.  
The third and sixth screens are not necessary for the MVP.

## Views/View Controllers/Classes
### Views
-InputTextField

### View Controllers
-GasMileageViewController
-GasPriceViewController
-MapSearchViewController
-MapViewController
-RouteViewController
-CalculationViewController
-VenmoViewController

## Data Models
N/A

# MVP Milestones
## Week 3
-Establish MVP  
-Finish gas price functionality

## Week 4
-Write basic instructions for user  
-Add instructions  
-Begin distance calculation functionality

# Week 5
-Finish distance calculation functionality  
-Begin Venmo payment functionality

# Week 6
-Finish Venmo payment functionality  
-Polish  

# Week 7
-Polish

# Week 8
-Polish