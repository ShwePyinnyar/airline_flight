In this project, I analyzed the `airline_flight_data` dataset and answered several analytical questions related to flight distribution, pricing trends, booking timing, and class differences.

---


### Q.1) What are the airlines in the dataset, accompanied by their frequencies?
Vistara has the highest flight frequency, accounting for approximately **43%** of the total flights.

### Q.2) Show Bar Graphs representing the Departure Time & Arrival Time.
Late night has the lowest frequency for both **Departure Time** and **Arrival Time**.

### Q.3) Show Bar Graphs representing the Source City & Destination City.
Delhi and Mumbai are the top two cities for both source and destination.  
Chennai has the lowest flight frequency in both categories.

### Q.4) Does price vary with airlines?
Yes.  
Vistara and Air_India are more expensive compared to other airlines.

### Q.5) Does ticket price change based on the departure time and arrival time?
Yes.  
The variation is especially noticeable for departure time, where the cheapest category is almost half the price of the second cheapest.

### Q.6) How does price change with Source and Destination?
Prices are mostly similar across cities.  
However, flights involving Delhi tend to be slightly cheaper, whether it is the source or destination.

### Q.7) How is the price affected when tickets are bought 1–2 days before departure?
Ticket prices increase when purchased 1–2 days before departure.  
On average, tickets cost approximately 5,000 more.

### Q.8) How does the ticket price vary between Economy and Business class?
Business class is almost 8 times more expensive than Economy class on average.  
Business class flights significantly increase the overall average price of Air_India and Vistara.  
Although, even their Economy class tickets are more expensive compared to other airlines.

### Q.9) What is the Average Price of a Vistara Business Class flight from Delhi to Hyderabad?
The average price is **47,939.84**.

---

## Additional Work Performed

- Removed duplicate records.
- Changed index.
- Checked for missing values.
- Performed groupby aggregations for frequency and pricing analysis.
- Created bar plots and categorical visualizations using Seaborn and Matplotlib.
- Added value labels and formatted axes for better presentation.
- Used filtering and conditional queries for route-specific analysis.
