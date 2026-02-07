# System Design FE
## 1. Requirements
### Functional / Core Requirements
1. Users and Navigation
* Users can browse the pizza menus
* Users can add pizza to the cart
* Users can view pizza details ( name, price, ingredients, size options)
* Users can navigate between the pages 
* You can purchase even if you are not logged in
2. Customization
* Users can choose pizza size ( small, medium, large)
* Users can select the crust type
* Users can add/remove toppings (ingredients)
* Users can select quantity
* Users can see price update in real time
3.Cart Management
* Users can view cart
* Users can edit cart items (toppings, quantity, crust type, size)
* Users can remove items from cart
* Cart persist on page refresh and during navigation
4. Authentication
* Users can sign up ( via email + password; or google)
* Users can log in
* Users can log out
* Users can continue as a guest
5. Checkout Flow
* Users can enter delivery details (address, phone number)
* Users can choose delivery or pickup
* Users can select a payment method
* Users can place order
* Users can see order confirmation
6. Order Tracking
* Users can view order status (preparing, baking, out for delivery/ ready to pick up, delivered)
* Users can view order history if logged in
7. Payments ( Frontend side)
* Users can enter payment info
* Users can handle payment success/failure 
* Users can retry payment
* Users can see loading and error states
8. Notifications & Feedback
* Users can see validation errors
* Users can see out-of-stock messages
* Users can receive confirmation messages
* Users can see success/error toasts
9. Search & Filtering
* Users can search pizza by name
* Users can filter by type (vegetarian/ non-vegetarian), price, and popularity
* Users can sort by price
10. Real-time delivery Map tracking
* User can see the delivery person’s live location on a map
* Map updates in real time (every few seconds)
* Users can see: restaurant location, delivery route, and delivery person marker
* Users can open tracking link from order confirmation page.
11. Dynamic Delivery Time Estimation
* User sees estimated delivery time in minutes
* ETA updates based on: time of day (lunch/dinner rush); distance; current order load; traffic conditions;

Frontend does not compute ETA, it: consumes an ETA API, updates UI based on server signals

12. AI Chatbot ( Order + Support)
* Users can chat with AI assistant
* Chatbot can: answer menu questions; suggest pizzas; track order status; help with issues (late delivery, wrong item)
* Chat persists during session
* Escalates to human support if needed

### Non-Functional Requirements
1. Performance
* Initial page load ≤ 2 seconds on 4G networks
* Menu page should render under 1 second
* Map updates should feel real-time (≤ 2–3 sec latency)
* lazy load: images, map SDK, AI chatbot widget
* Avoid blocking the main thread during checkout and map updates

2.Availability
* Frontend should be usable 24/7
* CDN-served static assets for high uptime

3.Security
* No sensitive data stored in frontend: (payment info, tokens)

4.Usability & Accessibility
* Responsive across: mobile, tablet, desktop
* Accessible design
* mobile-first




 






